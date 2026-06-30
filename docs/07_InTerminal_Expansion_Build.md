# Prompt Expander — In-Terminal Expansion Build Instructions

**Version:** 1.0  
**Date:** June 27, 2026  
**Purpose:** Replace HTML skill app as primary workflow. Expansion happens entirely inside the VS Code terminal.  
**Paste this entire block into the Prompt Expander Claude Code session.**

---

## What This Builds

Three components that make the prompt expander live INSIDE the VS Code terminal:

1. **expand_prompt.py** — Python script that takes a short prompt, reads project.yaml + constraints.yaml, runs keyword matching + BFS dependency tracing, and outputs structured expansion text
2. **UserPromptSubmit hook** — Fires BEFORE Claude Code processes the prompt, runs expand_prompt.py, injects output into context
3. **CLAUDE.md update** — New rule telling Claude Code to present options and wait for user choice

**User experience after this build:**

```
User types: "add percentile to ECL results" → presses Enter

Claude Code automatically shows:
──────────────────────────────────────────
ORIGINAL PROMPT: add percentile to ECL results

EXPANDED SCOPE:
  Primary: ecl-page, ecl-engine-backend-module
  Connected: ecl-api-service → ecl-engine-service → ecl-result-model
  Also verify: capital-page, disclosure-page, comparison-page
  Constraint: ecl-server-side-computation (breaking)

EXPANDED PROMPT:
  Add percentile breakdown (P50/P95/P99) to the ECL results view.

  Changes required:
  1. [ecl-page] — Add percentile chart components to the results display
  2. [ecl-engine-backend-module] — Add percentile fields to /api/v1/ecl/compute response
  3. [ecl-engine-service] — Compute P50/P95/P99 server-side during ECL calculation

  Verify after changes:
  - [ ] capital-page still renders (consumes ECL results)
  - [ ] disclosure-page still renders (consumes ECL results)
  - [ ] comparison-page handles new fields
  - [ ] Shared state "activeCycleId" not affected

  Constraints:
  - ecl-server-side-computation: All percentile calculations MUST be server-side

OPTIONS:
  [1] Use expanded prompt (recommended)
  [2] Use my original prompt as-is
  [3] Let me modify the expanded prompt
──────────────────────────────────────────

User types: 1 → Claude Code executes with full expanded scope
```

---

## Build Rules

- Execute ONE component at a time. Verify before moving to next.
- All file paths are relative to the ecl_platform/ root.
- The expand_prompt.py script must work independently of the sync script.
- The hook must not add more than 3 seconds to prompt submission.

---

## Component 1: expand_prompt.py

Create the file `scripts/expand_prompt.py` with the following content.

This script:
- Reads the user's prompt from stdin (piped by the hook)
- Loads project.yaml and constraints.yaml
- Identifies mentioned modules via keyword matching
- Traces dependencies via BFS
- Categorizes modules into primary, connected, and verify
- Finds applicable constraints
- Generates the formatted expansion block
- Outputs to stdout (which the hook injects into Claude Code's context)

```python
#!/usr/bin/env python3
"""
Prompt Expander — In-Terminal Expansion Script
===============================================
Called by the UserPromptSubmit hook. Reads a short prompt from stdin,
expands it using project.yaml and constraints.yaml, and outputs
structured context to stdout for injection into Claude Code.

Usage (called automatically by hook):
  echo "add percentile to ECL results" | python scripts/expand_prompt.py

Can also be run manually for testing:
  python scripts/expand_prompt.py "add percentile to ECL results"
"""

import json
import re
import sys
from pathlib import Path

try:
    import yaml
except ImportError:
    sys.exit(0)  # Silently exit if PyYAML not installed — don't block the prompt


ROOT = Path(__file__).resolve().parent.parent
PROJECT_YAML = ROOT / ".prompt-expander" / "project.yaml"
CONSTRAINTS_YAML = ROOT / ".prompt-expander" / "constraints.yaml"


def load_config():
    """Load project and constraints YAML files."""
    project = {}
    constraints = {}

    if PROJECT_YAML.exists():
        with open(PROJECT_YAML, encoding="utf-8") as f:
            project = yaml.safe_load(f) or {}

    if CONSTRAINTS_YAML.exists():
        with open(CONSTRAINTS_YAML, encoding="utf-8") as f:
            constraints = yaml.safe_load(f) or {}

    return project, constraints


def build_module_index(modules):
    """Build a lookup dict of module ID → module data."""
    return {m["id"]: m for m in modules}


def build_keyword_map(modules):
    """Generate keyword → module IDs mapping from module data."""
    kw_map = {}

    type_suffixes = {
        "page", "backend", "module", "service", "model",
        "feature", "component", "context", "middleware", "util"
    }

    for m in modules:
        mod_id = m["id"]
        parts = mod_id.split("-")

        # Clean parts: remove type suffixes
        clean = []
        for p in parts:
            if p in type_suffixes:
                break
            clean.append(p)

        # Single-word keywords
        for p in clean:
            if len(p) > 2:
                kw_map.setdefault(p, set()).add(mod_id)

        # Compound keywords (full clean name)
        if len(clean) >= 2:
            compound = " ".join(clean)
            kw_map.setdefault(compound, set()).add(mod_id)

        # Name-based keywords
        name = m.get("name", "").lower()
        for suffix in ["page", "module", "service", "model", "feature", "component"]:
            name = name.replace(suffix, "").strip()
        if len(name) > 2:
            kw_map.setdefault(name, set()).add(mod_id)

    # Domain-specific multi-word keywords
    domain = {
        "data management": ["data-management-page", "data-integration-backend-module", "data-integration-api-service", "ingestion-service"],
        "data integration": ["data-management-page", "data-integration-backend-module", "data-integration-api-service", "ingestion-service"],
        "reverse stress": ["reverse-stress-page", "reverse-stress-backend-module"],
        "forward stress": ["forward-stress-page"],
        "expert judgment": ["ej-page", "ej-backend-module"],
        "feature gate": ["feature-gates-page", "feature-gates-backend-module"],
        "cohort tags": ["cohort-tags-page", "cohort-tags-backend-module"],
    }

    valid_ids = {m["id"] for m in modules}
    for kw, ids in domain.items():
        existing = [i for i in ids if i in valid_ids]
        if existing:
            kw_map.setdefault(kw, set()).update(existing)

    return kw_map


def find_mentioned_modules(prompt, modules, module_index, keyword_map):
    """Identify modules mentioned or implied by the prompt."""
    mentioned = set()
    lower = prompt.lower()

    # Explicit [module: id] references
    for match in re.finditer(r'\[module:\s*([^\]]+)\]', prompt):
        mod_id = match.group(1).strip()
        if mod_id in module_index:
            mentioned.add(mod_id)

    # Keyword matching (longest match first for multi-word)
    sorted_keywords = sorted(keyword_map.keys(), key=len, reverse=True)
    for kw in sorted_keywords:
        if kw in lower:
            for mod_id in keyword_map[kw]:
                if mod_id in module_index:
                    mentioned.add(mod_id)

    # Direct ID and name matching
    for m in modules:
        if m["id"] in lower:
            mentioned.add(m["id"])
        if m.get("name") and m["name"].lower() in lower:
            mentioned.add(m["id"])

    return mentioned


def trace_dependencies(mentioned, module_index):
    """BFS through depends_on (full depth) and depended_by (one level)."""
    scope = set(mentioned)
    queue = list(mentioned)
    visited = set()

    while queue:
        mod_id = queue.pop(0)
        if mod_id in visited:
            continue
        visited.add(mod_id)

        mod = module_index.get(mod_id)
        if not mod:
            continue

        # Trace depends_on fully (push to queue)
        for dep in mod.get("depends_on", []):
            if dep not in scope and dep in module_index:
                scope.add(dep)
                queue.append(dep)

        # Trace depended_by one level (don't push to queue)
        for dep in mod.get("depended_by", []):
            if dep not in scope and dep in module_index:
                scope.add(dep)

    return scope


def find_constraints(scope, constraints_data):
    """Find constraints that apply to any module in scope."""
    if not constraints_data.get("constraints"):
        return []

    triggered = []
    for c in constraints_data["constraints"]:
        affects = c.get("affects", [])
        if not affects:
            continue
        if any(a in scope for a in affects):
            triggered.append(c)

    return triggered


def categorize_modules(mentioned, full_scope, module_index):
    """Split scope into primary (mentioned), connected, and verify."""
    primary = []
    connected = []
    verify = []

    for mod_id in full_scope:
        mod = module_index.get(mod_id, {})
        mod_type = mod.get("type", "")

        if mod_id in mentioned:
            primary.append(mod_id)
        elif mod_type in ("frontend-page", "frontend-component"):
            verify.append(mod_id)
        else:
            connected.append(mod_id)

    return primary, connected, verify


def build_scope_chain(primary, connected, module_index):
    """Build a readable scope chain: frontend → api → backend → service → model."""
    type_order = {
        "frontend-page": 0, "frontend-component": 1,
        "shared-util": 2, "backend-route": 3,
        "backend-service": 4, "database-model": 5,
        "middleware": 6, "config": 7
    }

    all_mods = primary + connected
    sorted_mods = sorted(all_mods, key=lambda m: type_order.get(module_index.get(m, {}).get("type", ""), 99))

    if not sorted_mods:
        return ""

    return " → ".join(sorted_mods)


def format_expansion(original_prompt, primary, connected, verify,
                     constraints, module_index, shared_state):
    """Format the full expansion output block."""
    lines = []

    lines.append("[PROMPT_EXPANDER_CONTEXT]")
    lines.append("")
    lines.append(f"ORIGINAL PROMPT: {original_prompt}")
    lines.append("")

    # Scope summary
    lines.append("EXPANDED SCOPE:")
    if primary:
        lines.append(f"  Primary: {', '.join(primary)}")
    if connected:
        lines.append(f"  Connected: {build_scope_chain([], connected, module_index)}")
    if verify:
        lines.append(f"  Also verify: {', '.join(verify)}")
    if constraints:
        for c in constraints:
            lines.append(f"  Constraint: {c['id']} ({c['severity']})")
    lines.append("")

    # Expanded prompt
    lines.append("EXPANDED PROMPT:")
    lines.append(f"  {original_prompt}")
    lines.append("")
    lines.append("  Changes required:")

    step = 1
    for mod_id in primary:
        mod = module_index.get(mod_id, {})
        desc = mod.get("description", "Needs review")
        lines.append(f"  {step}. [{mod_id}] — Modify: {desc}")
        step += 1

    for mod_id in connected:
        mod = module_index.get(mod_id, {})
        desc = mod.get("description", "Needs review")
        lines.append(f"  {step}. [{mod_id}] — Update if needed: {desc}")
        step += 1

    lines.append("")
    lines.append("  Verify after changes:")
    for mod_id in verify:
        mod = module_index.get(mod_id, {})
        lines.append(f"  - [ ] {mod_id} still functions correctly")

    # Shared state
    affected_state = set()
    all_in_scope = set(primary + connected + verify)
    for mod_id in all_in_scope:
        mod = module_index.get(mod_id, {})
        for key in mod.get("state_keys", []):
            affected_state.add(key)

    if affected_state:
        lines.append("")
        lines.append("  Shared state affected:")
        for key in sorted(affected_state):
            state_entry = None
            for s in shared_state:
                if s.get("key") == key:
                    state_entry = s
                    break
            if state_entry:
                consumers = ", ".join(state_entry.get("consumers", []))
                lines.append(f"  - {key}: consumed by {consumers}")
            else:
                lines.append(f"  - {key}")

    # Constraints
    if constraints:
        lines.append("")
        lines.append("  Constraints to respect:")
        for c in constraints:
            rule_short = c["rule"][:150] + "..." if len(c["rule"]) > 150 else c["rule"]
            lines.append(f"  - {c['id']} ({c['severity']}): {rule_short}")

    lines.append("")
    lines.append("OPTIONS:")
    lines.append("  [1] Use expanded prompt (recommended)")
    lines.append("  [2] Use my original prompt as-is")
    lines.append("  [3] Let me modify the expanded prompt")
    lines.append("")
    lines.append("[/PROMPT_EXPANDER_CONTEXT]")

    return "\n".join(lines)


def main():
    # Read prompt: from argument or stdin
    if len(sys.argv) > 1:
        prompt = " ".join(sys.argv[1:])
    else:
        try:
            raw_input = sys.stdin.read()
            # The hook pipes the user's prompt as JSON or plain text
            # Try to extract from JSON first (Claude Code hook format)
            try:
                data = json.loads(raw_input)
                prompt = data.get("prompt", data.get("content", raw_input))
            except (json.JSONDecodeError, TypeError):
                prompt = raw_input.strip()
        except Exception:
            sys.exit(0)

    if not prompt or len(prompt.strip()) < 3:
        sys.exit(0)  # Don't expand very short or empty prompts

    # Skip expansion for meta-commands
    skip_patterns = [
        r"^\d$",                    # Single digit (option selection)
        r"^(yes|no|y|n|proceed|stop|cancel|ok|done)$",  # Confirmations
        r"^(git |npm |pip |python |bash |ls |cat |cd |mkdir )",  # Shell commands
        r"^/",                       # Slash commands
    ]
    prompt_lower = prompt.strip().lower()
    for pattern in skip_patterns:
        if re.match(pattern, prompt_lower):
            sys.exit(0)

    # Load config
    project, constraints_data = load_config()
    modules = project.get("modules", [])
    shared_state = project.get("shared_state", [])

    if not modules:
        sys.exit(0)  # No config loaded — don't expand

    module_index = build_module_index(modules)
    keyword_map = build_keyword_map(modules)

    # Find mentioned modules
    mentioned = find_mentioned_modules(prompt, modules, module_index, keyword_map)

    if not mentioned:
        sys.exit(0)  # No modules detected — pass through without expansion

    # Trace dependencies
    full_scope = trace_dependencies(mentioned, module_index)

    # Categorize
    primary, connected, verify = categorize_modules(mentioned, full_scope, module_index)

    # Find constraints
    triggered = find_constraints(full_scope, constraints_data)

    # Format output
    output = format_expansion(
        prompt.strip(), primary, connected, verify,
        triggered, module_index, shared_state
    )

    # Print to stdout — the hook injects this into Claude Code's context
    print(output)


if __name__ == "__main__":
    main()
```

### Verify Component 1:

Test the script directly:

```bash
echo "add percentile to ECL results" | python scripts/expand_prompt.py
```

Expected: Shows the full expansion block with [PROMPT_EXPANDER_CONTEXT] tags, primary modules (ecl-page, ecl-engine-backend-module), connected modules, constraints, and the three options.

```bash
echo "fix the sidebar" | python scripts/expand_prompt.py
```

Expected: Shows expansion with sidebar-component as primary, zustand-store as connected.

```bash
echo "1" | python scripts/expand_prompt.py
```

Expected: No output (single digit is skipped — it's an option selection, not a prompt).

```bash
echo "git status" | python scripts/expand_prompt.py
```

Expected: No output (shell commands are skipped).

**All 4 tests must pass before proceeding.**

---

## Component 2: UserPromptSubmit Hook Registration

Update `.claude/settings.local.json` to add the prompt expansion hook.

Find the existing `"UserPromptSubmit"` section. It currently has only the Buddy hook:

```json
"UserPromptSubmit": [
  {
    "hooks": [
      {
        "type": "command",
        "command": "bash \"C:/Users/naras/Projects/12. Stress Test/ecl_platform/buddy/hooks/buddy-hook.sh\" prompt",
        "timeout": 120,
        "statusMessage": "Buddy observing prompt...",
        "async": true
      }
    ]
  }
]
```

Add the Prompt Expander hook to the SAME hooks array (the Buddy hook stays, this is added alongside it). The Prompt Expander hook must NOT be async — it needs to complete before Claude Code processes the prompt, so its output is included in the context:

```json
"UserPromptSubmit": [
  {
    "hooks": [
      {
        "type": "command",
        "command": "bash \"C:/Users/naras/Projects/12. Stress Test/ecl_platform/buddy/hooks/buddy-hook.sh\" prompt",
        "timeout": 120,
        "statusMessage": "Buddy observing prompt...",
        "async": true
      },
      {
        "type": "command",
        "command": "python scripts/expand_prompt.py",
        "timeout": 5,
        "statusMessage": "Expanding prompt scope...",
        "async": false
      }
    ]
  }
]
```

Key settings:
- `async: false` — CRITICAL. This makes Claude Code WAIT for the expansion before processing the prompt. If this were async, the expansion would arrive too late.
- `timeout: 5` — 5 seconds max. The expansion script should complete in under 2 seconds. If it hangs, it times out and the original prompt goes through unmodified.
- `statusMessage: "Expanding prompt scope..."` — User sees this briefly in the status bar.

Also add the permission for this script to the allow list:

```json
"Bash(python scripts/expand_prompt.py)"
```

### Verify Component 2:

Check that the settings.local.json is valid JSON:

```bash
python -c "import json; json.load(open('.claude/settings.local.json')); print('Valid JSON')"
```

Check that both hooks are present under UserPromptSubmit:

```bash
grep -c "expand_prompt\|buddy-hook.*prompt" .claude/settings.local.json
```

Expected: 2 (one for each hook)

---

## Component 3: CLAUDE.md Update — Expansion Response Protocol

Add a new section to CLAUDE.md, AFTER the "Prompt Interpretation Rules" section and BEFORE the "Structured Prompt Format" section.

Add this exact content:

```markdown
---

## Prompt Expander Response Protocol

When a user prompt includes a `[PROMPT_EXPANDER_CONTEXT]` block (automatically injected by the expansion hook), follow this protocol:

1. **ALWAYS present the expansion to the user.** Show:
   - The original prompt
   - The expanded scope (primary modules, connected modules, modules to verify)
   - The expanded prompt with numbered changes
   - The three options

2. **Present exactly these three options:**
   - **[1] Use expanded prompt (recommended)** — Execute the expanded prompt with full scope
   - **[2] Use my original prompt as-is** — Ignore the expansion, execute only what the user typed
   - **[3] Let me modify the expanded prompt** — Show the expanded prompt as editable text, wait for the user's revised version

3. **Wait for the user to respond with 1, 2, or 3.** Do NOT start coding before receiving the user's choice.

4. **Default behavior:**
   - If the user types `1` or just presses Enter: execute the expanded prompt
   - If the user types `2`: discard the expansion, execute the original prompt
   - If the user types `3`: present the expanded prompt text and say "Edit the prompt above and send your revised version. I'll execute that instead."

5. **After the user chooses option 1 or submits a modified prompt (option 3):**
   - Follow Rule 6 from Prompt Interpretation Rules (present the CHANGE PLAN before executing)
   - The expansion has already identified the scope — use it directly, don't re-analyze

6. **If no `[PROMPT_EXPANDER_CONTEXT]` block is present:** The expansion hook didn't fire (prompt was too short, no modules detected, or a meta-command). Process the prompt normally using the standard Prompt Interpretation Rules.

---
```

### Verify Component 3:

Read back the CLAUDE.md and verify:
- The "Prompt Expander Response Protocol" section exists
- It appears AFTER "Prompt Interpretation Rules" and BEFORE "Structured Prompt Format"
- It references `[PROMPT_EXPANDER_CONTEXT]` tags
- Option 1 is "Use expanded prompt (recommended)"
- Option 2 is "Use my original prompt as-is"
- Option 3 is "Let me modify the expanded prompt"
- It says to wait for user response before coding

---

## Integration Test

After all three components are built, restart Claude Code (close and reopen the terminal) to pick up the new hook registration.

Then test with these prompts:

**Test 1: Normal prompt with module detection**
```
add percentile breakdown to ECL results
```
Expected: Expansion appears with ecl-page, ecl-engine modules, options [1] [2] [3]. Type `1` → Claude Code proceeds with expanded scope.

**Test 2: Prompt with no recognizable modules**
```
what time is it
```
Expected: No expansion (script exits silently). Claude Code processes normally.

**Test 3: Shell command (should skip)**
```
git status
```
Expected: No expansion. Claude Code processes normally.

**Test 4: Option selection (should skip)**
```
1
```
Expected: No expansion. Claude Code processes the `1` as a response to a previous question.

**Test 5: Cross-cutting prompt**
```
change the activeCycleId state shape
```
Expected: Expansion shows zustand-store as primary, lists ALL 11+ consumers of activeCycleId, flags cycle-scoped-queries constraint as breaking.

**Test 6: Tier 2 structured prompt**
```
CHANGE: Fix filter reset on scenarios page
SCOPE: scenarios-page → scenario-api-service → scenario-backend-module
VERIFY: forward-stress-page, zustand-store
```
Expected: Expansion still fires and enriches the structured prompt with constraint checks and additional connected modules. Option 1 uses the merged result.

**All 6 tests must pass.**

---

## What Changes About the Existing System

| Component | Before | After |
|-----------|--------|-------|
| Tier 1 (automatic) | CLAUDE.md rules only | CLAUDE.md rules + expansion hook context |
| Tier 2 (structured) | Manual CHANGE/SCOPE/VERIFY format | Still works, now auto-enriched by hook |
| Tier 3 (visual) | HTML skill app (primary) | HTML skill app becomes reference only |
| Prompt flow | User → Claude Code | User → Hook → Expansion → Claude Code |
| Copy-paste needed | Yes (from skill app) | No — everything in terminal |
| User action per prompt | Type prompt + copy expanded | Type prompt + press 1 |

The HTML skill app (`skill-app/index.html`) remains available for visual reference — browsing modules, viewing the dependency table, checking constraints. But it is no longer in the critical path. The daily workflow is entirely in the terminal.

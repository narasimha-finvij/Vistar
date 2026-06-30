# Prompt Expander — Review Fix Instructions

**Paste this entire block into the Prompt Expander Claude Code session (VS Code terminal).**
**These fixes must be executed vertically — one file at a time, verify before moving to next.**

---

## Context

The code review found 7 issues across the build. All fixes must be made in the Prompt Expander codebase, NOT by Samiksha. The fixes are designed so the system auto-corrects during installation/setup — no manual intervention needed by team members.

---

## Fix 1: prompt-expander-hook.sh — Remove hardcoded paths, fix portability

Open `scripts/prompt-expander-hook.sh` and make these exact changes:

**Replace lines 4-8 (the ROOT, SYNC, PYTHON declarations) with:**

```bash
# Derive ROOT from the script's own location (works on any machine)
SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"
SYNC="$ROOT/scripts/sync_prompt_expander.py"

# Try project venv first (Windows), then Linux/macOS venv, then system python
if [ -f "$ROOT/backend/.venv/Scripts/python.exe" ]; then
  PYTHON="$ROOT/backend/.venv/Scripts/python.exe"
elif [ -f "$ROOT/backend/.venv/bin/python" ]; then
  PYTHON="$ROOT/backend/.venv/bin/python"
else
  PYTHON="python"
fi
```

**Replace line 12 (the grep -P line for file path extraction) with:**

```bash
FILE_PATH=$(echo "$INPUT" | sed -n 's/.*"file_path"[[:space:]]*:[[:space:]]*"\([^"]*\)".*/\1/p' | head -1)
```

This removes the grep -P dependency (not available on macOS) and replaces it with portable sed.

**Verify after fix:**
- Run: `bash -n scripts/prompt-expander-hook.sh` — should produce no syntax errors
- The script should contain NO hardcoded paths to `C:/Users/naras/` anywhere
- Run: `grep -c "naras" scripts/prompt-expander-hook.sh` — should return 0

---

## Fix 2: sync_prompt_expander.py — Remove dead code, auto-maintain depended_by, fix changelog format

Open `scripts/sync_prompt_expander.py` and make these changes:

### Fix 2a: Delete dead code

Delete the following two functions entirely — they are never called and the inline logic in run_scan() is correct and safer:

- `diff_modules()` (the function starting with `def diff_modules(current_ids, scanned_ids):`)
- `merge_scan_into_yaml()` (the function starting with `def merge_scan_into_yaml(yaml_data, scanned, category_label):`)

### Fix 2b: Add depended_by auto-maintenance

In the `run_scan()` function, AFTER the line that sets `yaml_data["modules"] = modules` (after all additions and removals are processed), add this block:

```python
        # Auto-maintain depended_by from depends_on
        id_set = {m["id"] for m in modules}
        for m in modules:
            m["depended_by"] = []
        for m in modules:
            for dep_id in m.get("depends_on", []):
                if dep_id in id_set:
                    target = next((x for x in modules if x["id"] == dep_id), None)
                    if target and m["id"] not in target["depended_by"]:
                        target["depended_by"].append(m["id"])
```

This ensures that every time a scan runs, ALL depended_by fields are recomputed from the depends_on data. No manual maintenance needed.

### Fix 2c: Fix changelog format

In the `update_changelog()` function, change the logic so new items use "Added:" and removed items use "Removed:" instead of all using "Modified:":

Replace all lines like:
```python
if added_pages: changes.append(f"  Frontend pages added: {', '.join(sorted(added_pages))}")
```

With this pattern:
```python
if added_pages: changes.append(("Added", f"Frontend pages: {', '.join(sorted(added_pages))}"))
if removed_pages: changes.append(("Removed", f"Frontend pages: {', '.join(sorted(removed_pages))}"))
```

And update the entry builder from:
```python
for c in changes:
    entry += f"- **Modified:**{c}\n"
```
To:
```python
for prefix, desc in changes:
    entry += f"- **{prefix}:** {desc}\n"
```

### Fix 2d: Add auto-detected module count warning

At the end of `run_scan()`, after the `print(f"Built: ...")` line, add:

```python
    auto_count = sum(1 for m in yaml_data.get("modules", []) if "auto-detected" in m.get("tags", []))
    if auto_count > 0:
        print(f"  Note: {auto_count} modules have 'auto-detected' tag — consider enriching their descriptions and dependencies")
```

**Verify after fix:**
- Run: `python scripts/sync_prompt_expander.py --scan --dry` — should complete without errors
- The output should show the auto-detected module count warning
- Run: `grep -c "def diff_modules\|def merge_scan_into_yaml" scripts/sync_prompt_expander.py` — should return 0 (dead code removed)

---

## Fix 3: sync_prompt_expander.py — Auto-generate keyword map in data.js

This is the most important fix. Instead of hardcoding the keyword map in index.html, generate it from the module data and embed it in data.js. The skill app then reads it from data.js like everything else.

### Fix 3a: Add keyword map generator to sync_prompt_expander.py

Add this function before `build_data_js()`:

```python
def generate_keyword_map(modules):
    """Generate a keyword-to-module-ID mapping from module data.
    
    Strategy:
    1. Extract words from module IDs (split on hyphens, drop suffixes like page/model/service)
    2. Extract words from module names
    3. Add multi-word compound keywords for domain terms
    4. Deduplicate and sort
    """
    keyword_map = {}
    
    # Type suffixes to strip when generating keywords
    type_suffixes = {
        "page", "backend-module", "service", "model", "feature",
        "component", "context", "middleware", "util"
    }
    
    for m in modules:
        mod_id = m["id"]
        
        # Extract keywords from module ID
        # e.g., "scenario-backend-module" → ["scenario"]
        # e.g., "data-integration-backend-module" → ["data", "integration", "data integration"]
        id_parts = mod_id.split("-")
        
        # Remove type suffix parts
        clean_parts = []
        skip_rest = False
        for part in id_parts:
            if part in type_suffixes or skip_rest:
                skip_rest = True
                continue
            clean_parts.append(part)
        
        # Add individual words as keywords (skip very short ones)
        for part in clean_parts:
            if len(part) > 2:
                keyword_map.setdefault(part, set()).add(mod_id)
        
        # Add compound keywords (2-word combinations)
        if len(clean_parts) >= 2:
            compound = " ".join(clean_parts)
            keyword_map.setdefault(compound, set()).add(mod_id)
        
        # Add the full clean name as a keyword
        name = m.get("name", "")
        if name:
            name_lower = name.lower()
            # Remove type words from name
            for suffix in ["page", "module", "service", "model", "feature", "component"]:
                name_lower = name_lower.replace(suffix, "").strip()
            if len(name_lower) > 2:
                keyword_map.setdefault(name_lower, set()).add(mod_id)
    
    # Add domain-specific compound keywords that span multiple modules
    domain_compounds = {
        "data management": ["data-management-page", "data-integration-backend-module", "data-integration-api-service", "ingestion-service"],
        "data integration": ["data-management-page", "data-integration-backend-module", "data-integration-api-service", "ingestion-service"],
        "reverse stress": ["reverse-stress-page", "reverse-stress-backend-module"],
        "forward stress": ["forward-stress-page"],
        "expert judgment": ["ej-page", "ej-backend-module"],
        "feature gate": ["feature-gates-page", "feature-gates-backend-module"],
        "sla dashboard": ["sla-dashboard-page", "sla-backend-module"],
        "tenant management": ["tenant-management-page", "multi-tenant-backend-module"],
        "bank config": ["bank-config-page", "regime-backend-module"],
        "cohort tags": ["cohort-tags-page", "cohort-tags-backend-module"],
    }
    
    valid_ids = {m["id"] for m in modules}
    for kw, mod_ids in domain_compounds.items():
        existing = [mid for mid in mod_ids if mid in valid_ids]
        if existing:
            keyword_map.setdefault(kw, set()).update(existing)
    
    # Convert sets to sorted lists for JSON serialization
    return {k: sorted(v) for k, v in sorted(keyword_map.items())}
```

### Fix 3b: Update build_data_js() to include keyword map

In `build_data_js()`, after loading project and constraints, add the keyword map generation and include it in the JS output:

```python
    modules = project.get("modules", [])
    keyword_map = generate_keyword_map(modules)
```

Update the `js_content` string to include:

```python
    js_content = f"""// Auto-generated by scripts/sync_prompt_expander.py
// Last built: {timestamp}
// Do not edit manually — run: python scripts/sync_prompt_expander.py

const PROJECT_DATA = {json.dumps(project, indent=2, ensure_ascii=False)};

const CONSTRAINT_DATA = {json.dumps(constraints, indent=2, ensure_ascii=False)};

const KEYWORD_MAP = {json.dumps(keyword_map, indent=2, ensure_ascii=False)};

const SYNC_METADATA = {{
  built: "{timestamp}",
  modules: {len(modules)},
  constraints: {len(constraints.get('constraints', []))},
  dependencies: {len(project.get('dependencies', []))},
  sharedState: {len(project.get('shared_state', []))},
  keywords: {len(keyword_map)}
}};
"""
```

**Verify after fix:**
- Run: `python scripts/sync_prompt_expander.py`
- Check `skill-app/data.js` — should now contain a `KEYWORD_MAP` object
- The keyword map should have entries for major domain terms (scenario, ecl, governance, etc.)

---

## Fix 4: index.html — Use auto-generated keyword map from data.js

Open `skill-app/index.html` and make these changes:

### Fix 4a: Replace the hardcoded keywords object

Find the `findMentionedModules` function. Replace the entire hardcoded `keywords` object (the `const keywords = { ... }` block, approximately lines 633-674) with:

```javascript
    // Use auto-generated keyword map from data.js, with fallback to empty
    const keywords = (typeof KEYWORD_MAP !== 'undefined') ? KEYWORD_MAP : {};
```

This single line replaces the entire hardcoded map. The keyword map is now auto-generated by the sync script every time data.js is rebuilt.

### Fix 4b: Update loadFromDataJs to show keyword count

In the `loadFromDataJs` function, update the status message to include keyword count:

Find the line:
```javascript
      statusEl.textContent = `Auto-loaded ${modules.length} modules, ${constraints.length} constraints${built}`;
```

Replace with:
```javascript
      const kwCount = typeof KEYWORD_MAP !== 'undefined' ? Object.keys(KEYWORD_MAP).length : 0;
      statusEl.textContent = `Auto-loaded ${modules.length} modules, ${constraints.length} constraints, ${kwCount} keywords${built}`;
```

### Fix 4c: Keep manual paste working

The manual paste path (via `loadConfig()`) doesn't have KEYWORD_MAP since it parses YAML directly. Add a fallback keyword generation for manual mode.

In `loadConfig()`, after the line `modules.forEach(m => { moduleIndex[m.id] = m; });`, add:

```javascript
        // Generate basic keyword map from module IDs for manual mode
        if (typeof KEYWORD_MAP === 'undefined' || connectionMode === 'manual') {
          window.KEYWORD_MAP = {};
          modules.forEach(m => {
            const parts = m.id.replace(/-page|-backend-module|-service|-model|-feature|-component/g, '').split('-');
            parts.forEach(part => {
              if (part.length > 2) {
                window.KEYWORD_MAP[part] = window.KEYWORD_MAP[part] || [];
                if (!window.KEYWORD_MAP[part].includes(m.id)) {
                  window.KEYWORD_MAP[part].push(m.id);
                }
              }
            });
          });
        }
```

**Verify after fix:**
- Open `skill-app/index.html` in a browser
- Choose "Auto-connect" — status should show keyword count
- Type "scenario" in the prompt → should still detect scenario-related modules
- Type "ecl" → should still detect ECL-related modules
- Run `python scripts/sync_prompt_expander.py --scan` to add any new modules
- Reload the skill app → new modules should be discoverable by keyword

---

## Fix 5: settings.local.json — Fix hook command path to be relative

Open `.claude/settings.local.json` and find the Prompt Expander hook entry under PostToolUse. 

Find:
```json
"command": "bash \"C:/Users/naras/Projects/12. Stress Test/ecl_platform/scripts/prompt-expander-hook.sh\""
```

Replace with a relative path. Since Claude Code runs from the project root, use:
```json
"command": "bash scripts/prompt-expander-hook.sh"
```

Note: The Buddy hooks also use absolute paths. Those are separate — only fix the Prompt Expander hook in this step. Buddy hook paths are Samiksha's responsibility.

Also find in the permissions allow list:
```json
"Bash(bash \"C:/Users/naras/Projects/12. Stress Test/ecl_platform/scripts/prompt-expander-hook.sh\")"
```

Replace with:
```json
"Bash(bash scripts/prompt-expander-hook.sh)"
```

**Verify after fix:**
- The settings.local.json should have no `naras` references in the Prompt Expander hook command
- Buddy hook paths are unchanged (they are NOT our responsibility)

---

## Verification Sequence

After all 5 fixes are applied, run this verification sequence:

```bash
# 1. Verify hook has no hardcoded paths
grep -c "naras" scripts/prompt-expander-hook.sh
# Expected: 0

# 2. Verify hook syntax is valid
bash -n scripts/prompt-expander-hook.sh
# Expected: no output (no errors)

# 3. Verify dead code is removed
grep -c "def diff_modules\|def merge_scan_into_yaml" scripts/sync_prompt_expander.py
# Expected: 0

# 4. Verify scanner runs clean
python scripts/sync_prompt_expander.py --scan --dry
# Expected: completes without errors, shows auto-detected count

# 5. Verify data.js includes keyword map
python scripts/sync_prompt_expander.py
grep -c "KEYWORD_MAP" skill-app/data.js
# Expected: at least 1

# 6. Verify settings.local.json prompt-expander hook uses relative path
grep "prompt-expander-hook" .claude/settings.local.json
# Expected: shows "bash scripts/prompt-expander-hook.sh" (no absolute path)
```

All 6 checks must pass before this fix is considered complete.

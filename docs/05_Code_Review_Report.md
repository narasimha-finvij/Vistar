# Prompt Expander — Code Review Report

**Date:** June 27, 2026  
**Reviewer:** Claude (claude.ai)  
**Build Executed By:** Claude Code (VS Code Terminal — Prompt Expander session)  
**Files Reviewed:** 9 files, ~10,300 lines total  

---

## Review Summary

**Overall Verdict: SOLID BUILD — no critical issues. Three deliverables are complete and correct. One deliverable (D1: Skill App) is partially complete — it has Team Mode working well but is missing Maintainer Mode and the dependency graph visualization.**

The build made two smart deviations from the architecture plan that I'd recommend keeping: using local keyword matching + BFS instead of the Anthropic API for expansion (faster, works offline, no cost), and using a data.js bridge file instead of a custom YAML parser in the browser (more reliable). Both are improvements.

---

## Deliverable Status

| Deliverable | Status | Notes |
|------------|--------|-------|
| D1: Skill App (Team Mode) | ✅ Complete | Keyword matching, BFS dependency tracing, constraint matching, copy-to-clipboard, connection splash, auto/manual loading — all working |
| D1: Skill App (Maintainer Mode) | ❌ Not built | No module editor, dependency editor, constraint editor, or config export |
| D1: Skill App (Dependency Graph) | ❌ Not built | No d3 visualization — module browser table exists as partial substitute |
| D2: Bootstrap Prompt/Scanner | ✅ Complete | Evolved into sync_prompt_expander.py — superior to paste-once prompt |
| D3: CLAUDE.md Template | ✅ Complete | All 8 interpretation rules present, dependency map populated, cross-cutting concerns documented |
| D4: Governance Templates | ⚠️ Partial | CODEOWNERS pattern established via settings.local.json and CLAUDE.md ownership notes, but dedicated CODEOWNERS file, OWNER file, branch protection guide, and team onboarding guide not yet created as separate files |

---

## File-by-File Review

### 1. sync_prompt_expander.py — PASS (2 issues)

**What it does well:**
- Clean incremental scanning: detects additions and removals vs. current YAML
- Safe removals: only removes modules tagged "auto-detected" — manually enriched modules are never deleted by the scanner
- Endpoint extraction via regex on FastAPI router decorators
- Class extraction from model files
- data.js generation with embedded JSON + metadata
- Auto-updates changelog with scan results
- --dry flag for safe previewing

**Issue S1 — Dead code (medium priority):**
Lines 258-302 define `diff_modules()` and `merge_scan_into_yaml()` — neither function is ever called. The actual merge logic lives inline in `run_scan()` (lines 451-513). The dead `merge_scan_into_yaml` doesn't use the `safe_removals` protection, so if it were accidentally called, it could unsafely delete manually-enriched modules.

**Recommendation:** Delete lines 258-302 (both functions). The inline logic in run_scan is correct and safer.

**Issue S2 — New modules get minimal auto-enrichment (low priority, by design):**
When the scanner adds a new frontend page, it sets `depends_on: ["zustand-store"]` and `state_keys: ["activeCycleId"]` as defaults. It does not parse the page's import statements to discover actual dependencies or API calls. The description says "Needs manual enrichment." This is intentional and acceptable, but it means newly added modules won't be fully covered by the expansion engine until manually enriched.

**Recommendation:** Document this as expected behavior. Optionally, add a coverage warning to the scanner output: "X modules have 'auto-detected' tag — consider enriching these."

---

### 2. prompt-expander-hook.sh — PASS (2 issues)

**What it does well:**
- Correctly differentiates YAML edits (rebuild only) from structural file edits (full scan)
- Structural file patterns match the project's actual conventions
- Falls back to system python if venv not found
- Suppresses stderr to avoid noisy output

**Issue H1 — Hardcoded ROOT path (high priority):**
Line 5: `ROOT="C:/Users/naras/Projects/12. Stress Test/ecl_platform"`

This is hardcoded to one machine. If a team member clones the repo, the hook fails silently. This directly conflicts with the governance goal of team-wide sharing.

**Recommendation:** Replace with a relative path derived from the script's location:
```bash
ROOT="$(cd "$(dirname "$0")/.." && pwd)"
```
Since the script lives at `scripts/prompt-expander-hook.sh` and ROOT should be one level up, this resolves correctly regardless of machine.

The PYTHON path has the same issue (line 7). Change to:
```bash
PYTHON="$ROOT/backend/.venv/Scripts/python.exe"
```
This is already relative to ROOT, so fixing ROOT fixes PYTHON too. But also note the path uses Windows-style `Scripts/` — for Linux/macOS team members, the venv path is `bin/python`. The fallback on line 10-12 handles this, but it's worth noting.

**Issue H2 — grep -P not portable (medium priority):**
Line 12: `grep -oP '"file_path"\s*:\s*"([^"]+)"'` uses Perl regex (`-P`), which is not available on macOS's default grep (BSD grep).

**Recommendation:** Replace with a more portable approach:
```bash
FILE_PATH=$(echo "$INPUT" | sed -n 's/.*"file_path"\s*:\s*"\([^"]*\)".*/\1/p' | head -1)
```

---

### 3. index.html (Skill App) — PASS (3 issues, 2 are missing features)

**What it does well:**
- Connection splash screen: clean UX for choosing auto vs. manual loading
- Settings panel: mode display, re-sync button, mode switching
- Module browser: searchable table, click to add module to prompt
- Keyword-to-module mapping: comprehensive map covering 40+ keywords for 80+ modules
- BFS dependency tracing through depends_on (full depth) and depended_by (one level) — correct asymmetry
- Constraint matching against all affected modules
- Shared state tracking and inclusion in expanded output
- Syntax-highlighted output with copy-to-clipboard
- Structured output matches the CHANGE/SCOPE/VERIFY/CHANGE PLAN/CONSTRAINTS/VERIFICATION format from the architecture
- Ctrl+Enter shortcut to expand

**Issue A1 — Hardcoded keyword map (high priority):**
Lines 633-674 define a static keyword-to-module mapping. When the scanner adds new modules (e.g., a new "reporting" module), the keyword map doesn't update automatically. The module browser table DOES update (it reads from data.js), but the natural language keyword matching doesn't.

**Recommendation:** Generate the keyword map from data.js at load time instead of hardcoding it. A simple approach:
```javascript
// Build keyword map dynamically from module data
const autoKeywords = {};
modules.forEach(m => {
  // Extract keywords from module ID
  const parts = m.id.replace(/-page|-backend-module|-service|-model|-feature/g, '').split('-');
  parts.forEach(part => {
    if (part.length > 2) { // skip short words
      autoKeywords[part] = autoKeywords[part] || [];
      autoKeywords[part].push(m.id);
    }
  });
});
// Merge with static overrides for multi-word keywords
Object.assign(autoKeywords, staticKeywordOverrides);
```
Keep the static map as overrides for multi-word keywords (e.g., "data management", "reverse stress", "expert judgment") but auto-generate single-word keywords from module IDs.

**Issue A2 — No dependency graph visualization (missing feature):**
The build plan (Step 11) specified a d3 force-directed graph showing modules as colored nodes with edges showing dependencies. The current implementation has a table-based module browser instead. The table is functional but doesn't show the visual dependency relationships that make cross-cutting impacts immediately apparent.

**Recommendation:** This is a significant missing feature for Tier 3 usage. Build as a follow-up: add a toggle between "Table" and "Graph" views in the Module Browser panel. The graph can use d3 with the exact specs from Step 11.

**Issue A3 — No Maintainer Mode (missing feature):**
The build plan (Step 13) specified a Maintainer Mode with module editing, dependency drawing, constraint management, and YAML export. The current implementation only has Team Mode.

**Recommendation:** Build as a follow-up. For now, the maintainer uses Claude Code directly to edit YAML files (which the sync script then picks up). This is a viable interim workflow.

---

### 4. data.js — PASS (no issues)

Correctly auto-generated. Contains full project and constraint data as JavaScript globals. SYNC_METADATA provides module/constraint/dependency counts and build timestamp. The "do not edit manually" comment is appropriate.

---

### 5. project.yaml — PASS (1 issue)

**What it does well:**
- 3670 lines, 80+ modules — comprehensive coverage
- Rich descriptions on manually-enriched modules
- Complete dependency chain (30+ explicit relationships with criticality ratings)
- 7 shared state entries with full producer/consumer mapping
- Proper type categorization (frontend-page, backend-route, database-model, etc.)
- Tags include tier information for prioritization

**Issue Y1 — depended_by not auto-maintained for new modules (medium priority):**
When the scanner adds a new module with `depends_on: ["auth-middleware"]`, it does NOT update auth-middleware's `depended_by` to include the new module. Over time, `depended_by` fields on existing modules drift out of sync with reality.

**Recommendation:** Add a post-processing step in `run_scan()` that recomputes all `depended_by` fields from the `depends_on` data:
```python
# After all modules are assembled:
for m in modules:
    m["depended_by"] = []
for m in modules:
    for dep_id in m.get("depends_on", []):
        target = next((x for x in modules if x["id"] == dep_id), None)
        if target:
            if m["id"] not in target["depended_by"]:
                target["depended_by"].append(m["id"])
```

---

### 6. constraints.yaml — PASS (no issues)

Excellent quality. 18 constraints across 5 types (architectural, business, client, security, convention). The addition of "security" as a type beyond the original schema is a good improvement — security constraints deserve their own category. All rules are specific, actionable, and reference concrete module IDs. Severity levels are appropriate. Source attributions provide traceability.

---

### 7. CLAUDE.md — PASS (no issues)

All 8 prompt interpretation rules are present and correctly written. The dependency map table covers the most important modules. Cross-cutting concerns are thoroughly documented (shared state, middleware chain, validation rules, auth/authorization, cycle stages). The Prompt Expander Sync section correctly documents when to run scans vs. rebuilds. Configuration reference section points to all three .prompt-expander/ files plus the skill app.

---

### 8. changelog.md — PASS (1 minor issue)

**Issue C1 — Auto-scan entries use "Modified:" for additions (low priority):**
The auto-scan entry uses "Modified: Features added: ..." — the format guide says "Added:" should be used for new items. This comes from the scanner's `update_changelog` function which always uses "Modified:".

**Recommendation:** Update `update_changelog()` in sync_prompt_expander.py to use "Added:" for new items and "Removed:" for deleted items, matching the format guide.

---

### 9. settings.local.json — PASS (no issues)

Hook correctly registered under PostToolUse with "Edit|Write" matcher. Runs alongside existing Buddy hooks without conflict (both are async, independent). Timeout of 30 seconds is reasonable for a scan operation. The hook's bash command is in the permissions allow list.

---

## Issue Priority Summary

### Must Fix Before Team Rollout

| ID | File | Issue | Fix Effort |
|----|------|-------|------------|
| H1 | prompt-expander-hook.sh | Hardcoded ROOT path — breaks on other machines | 5 min |
| H2 | prompt-expander-hook.sh | grep -P not portable to macOS | 5 min |

### Should Fix Soon

| ID | File | Issue | Fix Effort |
|----|------|-------|------------|
| A1 | index.html | Hardcoded keyword map — new modules not auto-discoverable | 30 min |
| Y1 | project.yaml (via scanner) | depended_by not auto-maintained | 15 min |
| S1 | sync_prompt_expander.py | Dead code (merge_scan_into_yaml) | 5 min |

### Missing Features (Follow-up Build)

| ID | File | Feature | Effort |
|----|------|---------|--------|
| A2 | index.html | Dependency graph visualization (d3) | 2-3 hours |
| A3 | index.html | Maintainer Mode (edit/export config) | 3-4 hours |
| D4 | governance/ | CODEOWNERS, OWNER, branch protection guide, onboarding guide | 1 hour |

### Nice to Have

| ID | File | Issue | Fix Effort |
|----|------|-------|------------|
| C1 | sync_prompt_expander.py | Changelog uses "Modified:" for additions | 10 min |

---

## Architectural Deviations from Build Plan (All Positive)

1. **Scanner is a Python script, not a paste-once prompt:** Better — it's repeatable, supports --dry runs, auto-invoked by hooks, and version-controlled.

2. **data.js bridge instead of custom YAML parser:** Better — eliminates browser-side YAML parsing, which was the riskiest part of Step 09.

3. **Local keyword + BFS instead of Anthropic API:** Better for daily use — instant, offline, no API costs. The API approach could be added later as an optional "deep expansion" mode for ambiguous prompts.

4. **PostToolUse hook for auto-sync:** Not in original plan. Excellent addition — solves the config staleness risk identified in the project plan's risk assessment.

5. **Connection splash with auto/manual:** Not in original plan. Good UX — makes the transition from data.js to manual paste seamless.

---

## Recommendation

Fix H1 and H2 (hook portability) before any team member uses this. Then fix A1 (keyword map auto-generation) to ensure new modules are discoverable. The missing features (graph, maintainer mode, governance docs) can be built in a follow-up phase — the system is usable for Tier 1, 2, and basic Tier 3 without them.

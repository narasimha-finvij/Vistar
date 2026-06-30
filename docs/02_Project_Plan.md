# Prompt Expander — Detailed Project Plan

**Version:** 1.0  
**Date:** June 26, 2026  
**Author:** Narasimha / Claude  
**Status:** Draft — Awaiting Review

---

## 1. Project Scope

### 1.1 In Scope

- Project configuration schema (YAML-based module registry, dependency map, constraints)
- CLAUDE.md template with prompt interpretation rules and quick dependency map
- Bootstrap scanner prompt for Claude Code (auto-generates config from codebase)
- React Skill app with Maintainer Mode and Team Mode
- Prompt expansion engine using Anthropic API
- Visual dependency graph and impact analysis
- Governance templates (CODEOWNERS, branch protection guide)
- Multi-project support (independent configs per project)
- Tier 1/2/3 usage patterns documentation

### 1.2 Out of Scope

- Real-time IDE plugin (VS Code extension) — future consideration
- Automated config updates on code commit (CI/CD hook) — future consideration
- Cross-project dependency tracking — future consideration
- Natural language voice input — future consideration
- Integration with project management tools (Jira, Linear) — future consideration

### 1.3 Success Criteria

- Bootstrap scanner successfully generates config for the Stress Test project
- Short prompts in Claude Code produce correctly scoped changes (validated with 5 test scenarios)
- Team members can use the Skill App without maintainer assistance
- Config changes are controlled through Git with CODEOWNERS protection
- Expansion accuracy: 90%+ of dependency chains correctly identified

---

## 2. Deliverables

### D1: Architecture Document
- **Content:** System architecture, component design, data flow, schemas
- **Format:** Markdown (.md)
- **Status:** Complete (this accompanies it)

### D2: Project Plan
- **Content:** This document — scope, milestones, timeline, risks
- **Format:** Markdown (.md)
- **Status:** Complete

### D3: Build Plan
- **Content:** Technical implementation steps, file-by-file build sequence
- **Format:** Markdown (.md)
- **Status:** Accompanying this document

### D4: Claude Code Instructions
- **Content:** Exact prompts to paste into Claude Code for bootstrap and setup
- **Format:** Markdown (.md)
- **Status:** Accompanying this document

### D5: CLAUDE.md Template
- **Content:** Pre-built template with interpretation rules, dependency map format
- **Format:** Markdown (.md)
- **Dependency:** None — standalone template, enhanced by bootstrap scanner

### D6: Configuration Schema Files
- **Content:** project.yaml template, constraints.yaml template, changelog.md template
- **Format:** YAML + Markdown
- **Dependency:** D5 (CLAUDE.md references these)

### D7: Bootstrap Scanner Prompt
- **Content:** Claude Code instruction set for auto-scanning a codebase
- **Format:** Markdown (contains the prompt text)
- **Dependency:** D5, D6 (scanner generates files in these formats)

### D8: Skill App (Standalone HTML)
- **Content:** Interactive prompt expander with Team Mode, module browser, constraint viewer
- **Format:** Standalone HTML (vanilla JS, no build step)
- **Dependency:** D6 (reads project.yaml via data.js), auto-loads from sync script output
- **Status:** Complete (Team Mode). Maintainer Mode and d3 graph are follow-up items.

### D9: Governance Templates
- **Content:** CODEOWNERS file, branch protection setup guide, OWNER file, team onboarding guide
- **Format:** Mixed (config files + documentation)
- **Dependency:** None -- standalone
- **Status:** Complete

### D10: Auto-Sync System
- **Content:** Python sync script, PostToolUse hook, data.js bridge, KEYWORD_MAP generator
- **Format:** Python + Bash + JavaScript
- **Dependency:** D6 (reads/writes project.yaml), D8 (generates data.js for Skill App)
- **Status:** Complete

### D11: In-Terminal Expansion
- **Content:** expand_prompt.py, UserPromptSubmit hook, CLAUDE.md Response Protocol
- **Format:** Python + JSON (settings.local.json)
- **Dependency:** D6 (reads config), D10 (shares keyword matching logic)
- **Status:** Complete (including two-pass hint system)

### D12: Team Setup Script
- **Content:** setup_prompt_expander.py -- one-command team onboarding
- **Format:** Python
- **Dependency:** D10, D11 (registers hooks for both)
- **Status:** Complete

---

## 3. Deliverable Dependency Chain

```
D1 (Architecture) ──────────────────────────────────────────┐
D2 (Project Plan) ──────────────────────────────────────────┤
D3 (Build Plan) ────────────────────────────────────────────┤ Planning
D4 (Claude Code Instructions) ─────────────────────────────┘ (Pre-build)
        │
        ▼
D5 (CLAUDE.md Template) ───────────────┐
D6 (Config Schema Files) ──────────────┤ Foundation
        │                              │ (Build Phase 1)
        ▼                              │
D7 (Bootstrap Scanner Prompt) ─────────┘
        │
        ▼
D8 (Skill App) ──────────────────────── Build Phase 2
        │
        ▼
D9 (Governance Templates) ──────────── Build Phase 3
        │
        ▼
    INTEGRATION TEST
    (Run on Stress Test project)
```

---

## 4. Milestones and Timeline

### Phase 0: Planning (Current)
- **Duration:** 1 session
- **Deliverables:** D1, D2, D3, D4
- **Exit Criteria:** Architecture approved, plans reviewed

### Phase 1: Foundation — Templates and Schemas
- **Duration:** 1 session
- **Deliverables:** D5, D6
- **Tasks:**
  - Create CLAUDE.md template with all sections
  - Create project.yaml schema with example data
  - Create constraints.yaml schema with example entries
  - Create changelog.md template
  - Validate that CLAUDE.md stays under size limits
- **Exit Criteria:** Templates can be manually filled for any project

### Phase 2: Bootstrap Scanner
- **Duration:** 1 session
- **Deliverables:** D7
- **Tasks:**
  - Write the multi-phase scanner prompt
  - Include Phase A (directory scan) instructions
  - Include Phase B (AI enrichment) instructions
  - Include Phase C (config generation) instructions
  - Include coverage check report format
  - Test with Stress Test project (if codebase accessible)
- **Exit Criteria:** Scanner prompt generates valid config when pasted into Claude Code

### Phase 3: Skill App — Core
- **Duration:** 1-2 sessions
- **Deliverables:** D8 (partial — Team Mode)
- **Tasks:**
  - Build project config loader (paste/upload YAML)
  - Build short prompt input interface
  - Implement expansion engine (Anthropic API integration)
  - Build expanded prompt display with copy functionality
  - Build visual dependency graph
  - Build impact summary view
- **Exit Criteria:** Team member can load config, type prompt, get expanded version

### Phase 4: Skill App — Maintainer Mode
- **Duration:** 1 session
- **Deliverables:** D8 (complete)
- **Tasks:**
  - Build module editor (add/edit/remove modules)
  - Build dependency editor (visual connection drawing)
  - Build constraint manager
  - Build config export (download updated YAML)
  - Build bootstrap scan trigger (generates scanner prompt)
- **Exit Criteria:** Maintainer can visually edit config and export valid YAML

### Phase 5: Governance and Integration
- **Duration:** 1 session
- **Deliverables:** D9
- **Tasks:**
  - Create CODEOWNERS template
  - Write branch protection setup guide
  - Create OWNER file template
  - Write team onboarding guide
  - Run integration test on Stress Test project
- **Exit Criteria:** Full system works end-to-end on one real project

---

## 5. Risk Assessment

### 5.1 High Priority Risks

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| CLAUDE.md too large, degrading Claude Code performance | Claude Code ignores or truncates context | Medium | Enforce 2000-line limit, keep detailed config in project.yaml |
| Bootstrap scanner misidentifies module boundaries | Incorrect dependency map leads to wrong expansion | Medium | Include manual review step in scanner, run coverage check |
| Team members don't adopt structured prompt format | Fall back to short prompts, defeating purpose | High | Tier 1 handles this automatically via CLAUDE.md — structured format is optional |
| Config becomes stale as architecture evolves | Expansions based on outdated dependencies | High | Changelog discipline, periodic re-scan reminders, coverage check |

### 5.2 Medium Priority Risks

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| Anthropic API rate limits in Skill App | Expansion fails during heavy team usage | Low | Cache common expansions, batch API calls |
| YAML config format too complex for maintainers | Maintainer avoids updating config | Medium | Skill App provides visual editor, scanner automates generation |
| Different team members have different Claude Code versions | Inconsistent CLAUDE.md interpretation | Low | Test with minimum supported version, document requirements |

### 5.3 Low Priority Risks

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| Git conflicts in .prompt-expander/ files | Merge issues during parallel development | Low | CODEOWNERS restricts edits to single maintainer |
| Skill App performance with large project configs | Slow rendering of dependency graph | Low | Paginate modules, lazy-load graph sections |

---

## 6. Team Roles for This Build

### During Build
- **Narasimha:** Requirements owner, architecture decisions, review and approval
- **Claude (claude.ai):** Implementation of all deliverables
- **Claude Code (VS Code):** Integration testing on Stress Test project

### Post-Build
- **Maintainer (per project):** Runs scanner, maintains config, approves changes
- **Team Members:** Consumers of the system — use Tiers 1/2/3

---

## 7. Post-Build Verification Plan

### Test Scenario 1: Simple Single-Module Change
- **Input:** "fix the loading spinner on the config tab"
- **Expected:** Claude Code identifies config-tab component, makes change, no cross-module impact
- **Verification:** Only config tab files modified

### Test Scenario 2: Cross-Module Change
- **Input:** "add percentile data to results tab"
- **Expected:** Claude Code identifies results-tab, traces to api-stress-results, finds export-tab shares the API, updates all three
- **Verification:** Results tab, API endpoint, and export tab all updated correctly

### Test Scenario 3: Constraint-Violating Change
- **Input:** "move the filter logic into the results tab component"
- **Expected:** Claude Code flags the "shared-filters" constraint, warns that other tabs depend on shared filter state
- **Verification:** Warning is surfaced before making changes

### Test Scenario 4: Tier 2 Structured Prompt
- **Input:** CHANGE/SCOPE/VERIFY format in terminal
- **Expected:** Claude Code follows explicit scope, runs verification
- **Verification:** Only scoped modules modified, verification passes

### Test Scenario 5: Tier 3 Skill App Expansion
- **Input:** Short prompt in Skill App
- **Expected:** Full expansion with dependency graph, impact summary, copyable prompt
- **Verification:** Copied prompt produces correct changes in Claude Code

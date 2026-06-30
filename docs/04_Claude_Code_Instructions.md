# Prompt Expander — Claude Code Instructions

**Version:** 1.0  
**Date:** June 26, 2026  
**Author:** Narasimha / Claude  
**Status:** Draft — Awaiting Review

---

## Overview

This document contains the exact prompts and instructions to paste into Claude Code (VS Code terminal) to set up and use the Prompt Expander system. Each section is a self-contained prompt block. Copy the entire block and paste it into Claude Code.

---

## Instruction 1: Bootstrap Scanner — Full Project Scan

**When to use:** First-time setup for a new project. Paste this entire block into Claude Code when you're in the project's root directory.

**Estimated time:** 3-5 minutes (depends on project size)

---

### Prompt Block (Copy Everything Below This Line)

```
I need you to scan this entire project and generate a Prompt Expander configuration. This configuration will help future Claude Code sessions understand the project architecture and correctly scope changes.

Follow these three phases exactly:

## PHASE A: DIRECTORY SCAN

1. Read package.json (or requirements.txt, go.mod, Cargo.toml — whatever dependency file exists) and identify:
   - Frontend framework and version
   - Backend framework and version
   - Database/ORM if present
   - Key libraries

2. Walk the frontend source directory (src/, app/, client/, frontend/ — find the correct one) and catalog:
   - Every page/route component (identify from router configuration)
   - Every major UI component (identify from directory structure — components with their own directory)
   - Shared components and utilities
   - State management approach (Redux, Context, Zustand, Pinia, etc.)
   - For each component: list its file path, what it does (from code/comments), and what it imports

3. Walk the backend source directory (server/, api/, backend/, routes/ — find the correct one) and catalog:
   - Every API route/endpoint with HTTP method and path
   - Every controller/handler
   - Every database model/schema
   - Every middleware
   - For each: list its file path, what it does, and what it imports

4. Parse import/require statements across ALL source files and build a dependency map:
   - Which frontend components import from which other files
   - Which API routes use which models
   - Which components call which API endpoints (look for fetch, axios, API calls)
   - Which modules share state (look for store imports, context consumers)

5. Identify shared state:
   - List every global state key/slice/store
   - For each: which components WRITE to it and which READ from it

## PHASE B: AI ENRICHMENT

6. Read the existing CLAUDE.md file (if it exists) and extract any architectural notes, conventions, or constraints already documented.

7. Read README.md and any files in docs/, specs/, or documentation/ directories. Extract:
   - Business rules
   - Client requirements
   - Design decisions and their rationale
   - Known limitations or technical debt

8. Review the code for patterns and conventions:
   - Error handling pattern (centralized middleware? per-route? try-catch?)
   - Authentication/authorization flow
   - Validation approach (where and how is input validated?)
   - Shared utilities that multiple modules depend on

9. For each dependency relationship found in Phase A, classify its criticality:
   - HIGH: Shared data source, shared state, authentication chain, middleware that multiple routes depend on
   - MEDIUM: Shared utility functions, shared type definitions, configuration
   - LOW: Shared styles, shared constants, type-only imports

## PHASE C: GENERATE CONFIG FILES

10. Create the directory `.prompt-expander/` in the project root.

11. Generate `.prompt-expander/project.yaml` with this exact structure:

project:
  name: "[project name from package.json or directory]"
  path: "[current working directory]"
  version: "1.0.0"
  last_scanned: "[current ISO timestamp]"
  stack:
    frontend: "[framework and version]"
    backend: "[framework and version]"
    database: "[database and ORM]"
    additional: [list other key tools]

modules:
  # For EACH component/route/model/service discovered, create an entry:
  - id: "[kebab-case-unique-id]"
    type: "[frontend-page|frontend-component|backend-route|backend-service|database-model|shared-util|middleware|config]"
    name: "[Human Readable Name]"
    path: "[relative/path/from/root]"
    files: [list of key files]
    description: "[1-2 sentence description of what this module does]"
    depends_on: [list of module IDs this depends on]
    depended_by: [list of module IDs that depend on this]
    api_endpoints: [list of endpoints if applicable]
    state_keys: [list of shared state keys if applicable]
    tags: [categorization tags]

dependencies:
  # For EACH dependency relationship, create an entry:
  - from: "[source module ID]"
    to: "[target module ID]"
    relationship: "[fetches from|writes to|shares state with|imports from|validates for]"
    direction: "[forward|backward|bidirectional]"
    criticality: "[high|medium|low]"
    notes: "[why this dependency exists]"

shared_state:
  # For EACH piece of shared state:
  - key: "[state key name]"
    description: "[what this state represents]"
    producers: [module IDs that write]
    consumers: [module IDs that read]
    scope: "[global|page|component]"

12. Generate `.prompt-expander/constraints.yaml`:

constraints:
  # For EACH business rule, architectural constraint, or convention:
  - id: "[kebab-case-id]"
    type: "[architectural|business|client|convention]"
    rule: "[plain language description of the rule]"
    affects: [module IDs this applies to]
    severity: "[breaking|warning|info]"
    source: "[where this rule was found: CLAUDE.md, README, code comments, etc.]"
    added: "[current ISO date]"

13. Generate `.prompt-expander/changelog.md`:

## Changelog

### [today's date]
- **Bootstrap scan completed** — Initial configuration generated
- **Modules found:** [count]
- **Dependencies mapped:** [count]  
- **Constraints extracted:** [count]
- **Coverage:** [percentage of source files mapped to modules]

14. Update CLAUDE.md (preserve existing content, add these sections if missing):

Add a "## Architecture Quick Reference" section with:
- A dependency table: Module | Type | Depends On | Depended By | API Endpoints
- A shared state table: State Key | Producers | Consumers

Add a "## Prompt Interpretation Rules" section with these rules:
1. When I mention a component or module by name, ALWAYS check the dependency map in .prompt-expander/project.yaml before making changes
2. If a module has HIGH criticality dependencies, list them in your plan before coding
3. If a change affects an API endpoint, check ALL frontend consumers of that endpoint
4. If a change touches shared state, verify ALL consumers still work correctly
5. For any change, check .prompt-expander/constraints.yaml for applicable rules
6. When I use the structured format (CHANGE/SCOPE/VERIFY), follow the explicit scope but cross-reference with the dependency map for anything I might have missed
7. After completing changes, run verification on all modules listed in the depended_by field of affected modules
8. Never silently narrow scope — if my request implies changes to connected modules, include them

Add a "## Cross-Cutting Concerns" section listing:
- Shared state keys and their consumers
- Middleware chains that multiple routes depend on
- Validation rules that span multiple modules
- Authentication/authorization flow touchpoints

## PHASE D: COVERAGE REPORT

15. After generating all files, produce a coverage report:
   - Total source files in project: [count]
   - Files mapped to modules: [count] ([percentage]%)
   - Unmapped files: [list each with path]
   - Modules with no dependencies defined: [list]
   - Potential missing dependencies: [list any imports you found but didn't map]

Present this report and ask me to review before finalizing.
```

### End of Bootstrap Scanner Prompt Block

---

## Instruction 2: Re-Scan After Architecture Changes

**When to use:** After significant architectural changes (new modules added, APIs restructured, major refactoring). Paste this into Claude Code.

---

### Prompt Block

```
Re-scan this project and update the Prompt Expander configuration. The existing config is in .prompt-expander/ and the quick reference is in CLAUDE.md.

DO NOT start from scratch. Instead:
1. Read the existing .prompt-expander/project.yaml
2. Scan the codebase for changes since last_scanned date
3. Identify: new files/modules not in config, deleted files/modules still in config, changed dependencies
4. Present a diff of what changed
5. After I approve, update project.yaml, constraints.yaml, and CLAUDE.md
6. Add an entry to changelog.md describing what changed
7. Update the last_scanned timestamp
```

---

## Instruction 3: Tier 2 Structured Prompt Format

**When to use:** For moderate-complexity changes where you want to explicitly set the scope. Use this format directly in Claude Code.

---

### Format Template

```
CHANGE: [What you want to do — one clear sentence]
SCOPE: [module-id] → [module-id] → [module-id]  (use arrows to show the dependency chain)
VERIFY: [comma-separated list of modules or features to verify after changes]
CONSTRAINT: [optional — any specific rules to follow]
```

### Examples

**Example 1: UI Enhancement with API Impact**
```
CHANGE: Add percentile breakdown (P50, P95, P99) to the results tab charts
SCOPE: results-tab → api-stress-results → test-runs-model
VERIFY: export-tab (shares API), dashboard filters, chart rendering
CONSTRAINT: Percentile calculations must happen server-side, not in frontend
```

**Example 2: Backend Refactor**
```
CHANGE: Split the monolithic /api/stress-results endpoint into /results/summary and /results/detailed
SCOPE: api-stress-results → results-tab → export-tab → compare-tab
VERIFY: All three frontend tabs handle the new endpoint paths, error handling middleware still applies
```

**Example 3: Bug Fix with Known Side Effects**
```
CHANGE: Fix the filter reset bug where changing date range doesn't update results
SCOPE: filter-service → results-tab → export-tab → compare-tab
VERIFY: All tabs reflect filter changes, no stale data in any tab
CONSTRAINT: Filter state is shared — do not duplicate filter logic per tab
```

**Example 4: Database Schema Change**
```
CHANGE: Add a 'tags' column to the test_runs table for categorizing stress tests
SCOPE: test-runs-model → api-stress-results → api-test-config → results-tab → config-tab
VERIFY: Migration runs cleanly, existing data handles null tags, API returns tags field, frontend renders tags
```

---

## Instruction 4: Add a New Constraint

**When to use:** When a new business rule, client requirement, or architectural decision needs to be recorded. Paste into Claude Code.

---

### Prompt Block

```
Add a new constraint to .prompt-expander/constraints.yaml:

Rule: [describe the rule in plain language]
Type: [architectural / business / client / convention]
Affects: [list the module IDs this applies to]
Severity: [breaking / warning / info]
Source: [where this rule came from — client meeting, architecture decision, etc.]

Also update CLAUDE.md Cross-Cutting Concerns section if this constraint involves shared state or middleware.
Add a changelog entry for this addition.
```

---

## Instruction 5: Add a New Module to Config

**When to use:** When you've added a new component, API route, or model that isn't in the config yet. Paste into Claude Code.

---

### Prompt Block

```
I've added a new [component/route/model/service] to the project. Scan it and add it to the Prompt Expander config:

Location: [file path or directory]
Purpose: [what it does]

Steps:
1. Read the new files at the location above
2. Identify its dependencies (what does it import? what API does it call? what state does it use?)
3. Identify what depends on it (what imports it? what calls it?)
4. Add a new module entry to .prompt-expander/project.yaml
5. Add dependency entries for all relationships
6. Update the depended_by field of any existing modules that this new module depends on
7. Check if any existing constraints apply to this new module
8. Update the CLAUDE.md quick dependency map table
9. Add a changelog entry
```

---

## Instruction 6: Validate Config Accuracy

**When to use:** Periodically (weekly or after several changes) to ensure the config still matches reality. Paste into Claude Code.

---

### Prompt Block

```
Validate the Prompt Expander configuration against the current codebase:

1. Read .prompt-expander/project.yaml
2. For each module in the config:
   a. Verify the path still exists
   b. Verify the listed files still exist
   c. Check if the imports have changed (new dependencies not in config, removed dependencies still in config)
   d. Verify api_endpoints still match actual routes
3. Scan for new source files not in any module
4. Check for deleted files still referenced in modules

Report:
- Modules with stale data: [list]
- New files not in config: [list]
- Deleted files still in config: [list]
- Changed dependencies: [list with old → new]
- Coverage: [percentage]

Do NOT auto-fix. Present the report and wait for my review.
```

---

## Instruction 7: Generate Expanded Prompt from Short Input

**When to use:** When you want Claude Code to explicitly expand a short prompt before acting on it, without using the Skill App. Paste this prefix before your actual prompt.

---

### Prompt Block

```
Before executing the following request, expand it using the Prompt Expander config:

1. Read .prompt-expander/project.yaml and .prompt-expander/constraints.yaml
2. Identify which modules my request affects
3. Walk the dependency graph outward from those modules
4. Check for applicable constraints
5. Present the expanded scope to me in this format:

   EXPANDED SCOPE:
   - Primary modules: [list]
   - Connected modules: [list with relationship]
   - Constraints triggered: [list]
   - Verification needed: [list]
   
   PROPOSED CHANGES:
   [numbered list of what you'll do in each module]
   
   RISKS:
   [any potential issues]

6. Wait for my approval before making any changes.

MY REQUEST: [your short prompt goes here]
```

---

## Instruction 8: Team Member Quick Start

**When to use:** Share this with team members so they know how to use the system. They paste this into Claude Code on their first session.

---

### Prompt Block (for team members)

```
Read the CLAUDE.md file and .prompt-expander/project.yaml in this project root. These contain the project's architecture map, dependency graph, and prompt interpretation rules.

For this session and all future sessions:
- When I ask for changes, always check the dependency map before starting
- If my request affects a module with high-criticality dependencies, tell me what else might be impacted
- Follow the Prompt Interpretation Rules in CLAUDE.md
- If I use the CHANGE/SCOPE/VERIFY format, follow it exactly but cross-reference with the dependency map

Confirm you've read the config by listing the project name and the number of modules and constraints found.
```

---

## Quick Reference Card

Save this for daily use — the minimum you need to remember:

```
┌──────────────────────────────────────────────────────────┐
│                PROMPT EXPANDER QUICK REFERENCE            │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  TIER 1 (automatic):                                     │
│  Just type normally. CLAUDE.md handles scope.            │
│                                                          │
│  TIER 2 (structured):                                    │
│  CHANGE: [what]                                          │
│  SCOPE: [module] → [module] → [module]                   │
│  VERIFY: [what to check after]                           │
│                                                          │
│  TIER 3 (full expansion):                                │
│  Use the Skill App in claude.ai                          │
│                                                          │
│  MAINTENANCE:                                            │
│  New module → paste Instruction 5                        │
│  Architecture change → paste Instruction 2               │
│  Weekly check → paste Instruction 6                      │
│                                                          │
│  CONFIG FILES:                                           │
│  .prompt-expander/project.yaml    ← module registry      │
│  .prompt-expander/constraints.yaml ← business rules      │
│  .prompt-expander/changelog.md    ← change history       │
│  CLAUDE.md                        ← quick reference      │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

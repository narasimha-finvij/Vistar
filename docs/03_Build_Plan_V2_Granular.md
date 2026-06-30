# Prompt Expander — Granular Vertical Build Plan

**Version:** 2.0  
**Date:** June 26, 2026  
**Build Philosophy:** Vertical, Sequential, Quality-First  
**Execution:** Single Claude Code session, one step at a time  

---

## Build Rules

1. Execute ONE step at a time. Do not read ahead or begin the next step.
2. Each step has a PREREQUISITE, ACTION, EXPECTED OUTPUT, QUALITY CHECK, and ACCEPTANCE GATE.
3. Do not proceed past a gate until the acceptance criteria are met.
4. If a step fails the quality check, fix it within that step before moving to the gate.
5. Every file produced must be verified by reading it back and comparing to the expected output.
6. No assumptions. If information is needed, ask. If a file path is uncertain, search for it.
7. The maintainer (Narasimha) reviews and approves at each gate before the next step begins.

---

## Step Map

```
Step 01 → Project Discovery (understand what exists)
   ↓ GATE 01: Project structure confirmed
Step 02 → CLAUDE.md Template Creation
   ↓ GATE 02: Template validated
Step 03 → project.yaml Schema Creation
   ↓ GATE 03: Schema validated
Step 04 → constraints.yaml Schema Creation
   ↓ GATE 04: Schema validated
Step 05 → changelog.md Template Creation
   ↓ GATE 05: Template validated
Step 06 → Bootstrap Scanner Prompt — Phase A (Directory Scan)
   ↓ GATE 06: Phase A prompt tested
Step 07 → Bootstrap Scanner Prompt — Phase B (AI Enrichment)
   ↓ GATE 07: Phase B prompt tested
Step 08 → Bootstrap Scanner Prompt — Phase C (Config Generation)
   ↓ GATE 08: Full scanner prompt assembled and verified
Step 09 → Skill App — State Architecture and Config Parser
   ↓ GATE 09: Parser handles all config formats correctly
Step 10 → Skill App — Expansion Engine (API Integration)
   ↓ GATE 10: Expansion produces correct output for test cases
Step 11 → Skill App — Dependency Graph Visualization
   ↓ GATE 11: Graph renders correctly for test config
Step 12 → Skill App — Team Mode UI (Complete)
   ↓ GATE 12: Full Team Mode workflow functional
Step 13 → Skill App — Maintainer Mode UI (Complete)
   ↓ GATE 13: Full Maintainer Mode workflow functional
Step 14 → Governance Templates
   ↓ GATE 14: All governance files created
Step 15 → Integration Verification
   ↓ GATE 15: System works end-to-end
```

---
---

## STEP 01: Project Discovery

### Prerequisite
- Claude Code is open in the project root directory
- The project has source code (frontend and/or backend)

### Purpose
Understand the project structure before building anything. This step produces NO files. It produces only a DISCOVERY REPORT that the maintainer reviews.

### Action

Paste this exact prompt into Claude Code:

```
I need you to examine this project and produce a DISCOVERY REPORT. Do NOT create any files. Only read and report.

Execute these commands in order and record the results:

COMMAND 1: Show the top-level directory structure.
Run: ls -la
Record: Every file and directory at the root level.

COMMAND 2: Identify the tech stack.
Run: cat package.json
If package.json does not exist, try: cat requirements.txt, cat go.mod, cat Cargo.toml, cat pom.xml, cat build.gradle
Record: 
  - Project name (from "name" field)
  - Every dependency listed under "dependencies" and "devDependencies"
  - Every script listed under "scripts"

COMMAND 3: Show the full directory tree (source files only).
Run: find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" -o -name "*.py" -o -name "*.java" -o -name "*.go" -o -name "*.vue" -o -name "*.svelte" \) | grep -v node_modules | grep -v dist | grep -v build | grep -v .next | grep -v __pycache__ | sort
Record: The complete list of source files.

COMMAND 4: Count source files by directory.
Run: find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" -o -name "*.py" \) | grep -v node_modules | grep -v dist | sed 's|/[^/]*$||' | sort | uniq -c | sort -rn
Record: File count per directory.

COMMAND 5: Check for existing CLAUDE.md.
Run: cat CLAUDE.md
If it exists, record its full content.
If it does not exist, record: "No CLAUDE.md found."

COMMAND 6: Check for existing documentation.
Run: find . -type f \( -name "README.md" -o -name "*.md" \) | grep -v node_modules | sort
For each markdown file found, run: head -20 [filename]
Record: The list and first 20 lines of each.

COMMAND 7: Identify the frontend framework.
Run these checks in order, stop at the first match:
  a. grep -r "next" package.json | head -5  → If found: "Next.js"
  b. grep -r "react" package.json | head -5  → If found: "React"
  c. grep -r "vue" package.json | head -5   → If found: "Vue"
  d. grep -r "angular" package.json | head -5 → If found: "Angular"
  e. grep -r "svelte" package.json | head -5  → If found: "Svelte"
  f. If none match: "Unknown frontend — ask maintainer"
Record: The framework name and version.

COMMAND 8: Identify the backend framework.
Run these checks in order, stop at the first match:
  a. grep -r "express" package.json | head -5    → If found: "Express"
  b. grep -r "fastify" package.json | head -5    → If found: "Fastify"
  c. grep -r "nest" package.json | head -5       → If found: "NestJS"
  d. grep -r "django" requirements.txt | head -5  → If found: "Django"
  e. grep -r "flask" requirements.txt | head -5   → If found: "Flask"
  f. grep -r "fastapi" requirements.txt | head -5 → If found: "FastAPI"
  g. If none match: "Unknown backend — ask maintainer"
Record: The framework name and version.

COMMAND 9: Identify the database.
Run these checks:
  a. grep -r "postgres\|pg\|sequelize\|prisma\|typeorm\|knex\|mongoose\|mongodb\|mysql\|sqlite\|redis" package.json | head -10
  b. Look for: prisma/schema.prisma, models/, migrations/, schema/
  Run: find . -type f \( -name "schema.prisma" -o -name "*.model.ts" -o -name "*.model.js" -o -name "*.schema.ts" \) | grep -v node_modules | sort
Record: Database type, ORM, and model file locations.

COMMAND 10: Identify the router/routing configuration.
Run: find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" \) | grep -v node_modules | xargs grep -l "Route\|createBrowserRouter\|useRoutes\|router\.\|app\.get\|app\.post\|app\.use\|Router()" 2>/dev/null | sort
Record: Every file that contains routing logic.

Now produce the DISCOVERY REPORT in this exact format:

=== DISCOVERY REPORT ===

PROJECT NAME: [from package.json]
PROJECT PATH: [current working directory]

TECH STACK:
  Frontend: [framework] [version]
  Backend: [framework] [version]
  Database: [type] via [ORM]
  Key Libraries: [list the important ones]

DIRECTORY STRUCTURE:
  Frontend root: [path, e.g., src/, client/, app/]
  Backend root: [path, e.g., server/, api/, backend/]
  Shared/Common: [path if exists]
  Config: [path to config files]

SOURCE FILE COUNT:
  Total source files: [number]
  Frontend files: [number]
  Backend files: [number]
  Other: [number]

ROUTING FILES:
  Frontend routes: [list files]
  Backend routes: [list files]

DATABASE MODELS:
  Model files: [list files]

EXISTING DOCUMENTATION:
  CLAUDE.md: [exists / does not exist]
  README.md: [exists / does not exist]
  Other docs: [list]

UNKNOWNS (need maintainer input):
  [list anything that could not be determined]

=== END REPORT ===
```

### Expected Output
A DISCOVERY REPORT in the exact format above, with all fields populated or marked as unknown.

### Quality Check
1. Every COMMAND (1-10) was executed — verify by checking that each section of the report has data
2. No fields are left as placeholder text like "[from package.json]"
3. Source file count matches what COMMAND 3 and COMMAND 4 produced
4. Tech stack identification is specific (includes versions, not just "React")
5. If any field says "Unknown," it lists what was attempted and why it failed

### Acceptance Gate 01
- [ ] Discovery report is complete with all sections filled
- [ ] Maintainer has reviewed the report and confirmed accuracy
- [ ] Any unknowns have been resolved through maintainer input
- [ ] The tech stack, directory structure, and file locations are confirmed

**Do not proceed to Step 02 until Gate 01 is passed.**

---
---

## STEP 02: CLAUDE.md Template Creation

### Prerequisite
- Gate 01 passed
- Discovery report is available with confirmed project details

### Purpose
Create the CLAUDE.md template file. This is a TEMPLATE with placeholder sections — it will be populated with real data by the bootstrap scanner in Steps 06-08. At this stage, the template structure and the prompt interpretation rules are the deliverable.

### Action

Paste this exact prompt into Claude Code:

```
Create a file called CLAUDE.md in the project root with the following exact content. Do NOT auto-fill any placeholder sections. Only the PROMPT INTERPRETATION RULES and STRUCTURED PROMPT FORMAT sections contain real content. Everything else is a placeholder that the bootstrap scanner will populate later.

Use this exact content:

# [PROJECT_NAME] — Architecture Reference

## Project Overview
<!-- BOOTSTRAP: This section is auto-generated by the bootstrap scanner -->
**Name:** [PROJECT_NAME]
**Stack:** [FRONTEND] + [BACKEND] + [DATABASE]
**Description:** [TO BE GENERATED]

---

## Quick Dependency Map

<!-- BOOTSTRAP: This table is auto-generated by the bootstrap scanner -->
<!-- Each row maps a module to its dependencies -->

| Module | Type | Depends On | Depended By | API Endpoints | Shared State |
|--------|------|------------|-------------|---------------|--------------|
| _populated by scanner_ | | | | | |

---

## Prompt Interpretation Rules

When processing any change request in this project, follow these rules in order:

1. **IDENTIFY SCOPE FIRST.** Before writing any code, read the Quick Dependency Map above and .prompt-expander/project.yaml. Identify every module affected by the requested change, including modules connected through dependencies.

2. **NEVER SILENTLY NARROW SCOPE.** If the user mentions one component but the dependency map shows other components share the same API endpoint, state, or data source — include those in your scope. Tell the user: "This change also affects [module] because [reason]."

3. **TRACE THE FULL CHAIN.** For any change, trace this path:
   - Frontend component → API endpoint it calls → Backend route handler → Database model → Other frontend components that use the same API endpoint
   - If any link in this chain needs modification, include it in your plan.

4. **CHECK CONSTRAINTS BEFORE CODING.** Read .prompt-expander/constraints.yaml. If any constraint applies to the affected modules, state the constraint and explain how your changes comply with it. If your proposed changes would violate a constraint, stop and ask the user.

5. **SHARED STATE IS A RED FLAG.** If the Quick Dependency Map shows a Shared State entry for any affected module, check every consumer of that state. A change to shared state affects all consumers.

6. **PRESENT YOUR PLAN BEFORE EXECUTING.** For any change touching 2 or more modules, present your plan in this format before writing code:

   ```
   CHANGE PLAN:
   1. [Module A] — [what changes and why]
   2. [Module B] — [what changes and why]
   3. [Module C] — [verification only, no changes needed]
   
   CONSTRAINTS CHECKED:
   - [constraint ID]: [compliant / at risk — explain]
   
   VERIFICATION AFTER CHANGES:
   - [ ] [Module X] still works because [reason]
   - [ ] [Shared state Y] is not corrupted
   ```

7. **AFTER CHANGES, VERIFY.** After completing all changes, check every module listed in the "Depended By" column of affected modules. Confirm they still function correctly. Report any issues.

8. **STRUCTURED PROMPT OVERRIDE.** If the user provides a prompt in the CHANGE/SCOPE/VERIFY format, follow the explicit scope exactly. But still cross-reference with the dependency map — if the user missed a connected module, mention it.

---

## Structured Prompt Format

For moderate-complexity changes, use this format:

```
CHANGE: [What you want to do — one clear sentence]
SCOPE: [module-id] → [module-id] → [module-id]
VERIFY: [comma-separated list of modules to verify after]
CONSTRAINT: [optional — specific rules to follow]
```

---

## Cross-Cutting Concerns

<!-- BOOTSTRAP: This section is auto-generated by the bootstrap scanner -->

### Shared State
| State Key | Description | Written By | Read By |
|-----------|-------------|------------|---------|
| _populated by scanner_ | | | |

### Middleware Chain
<!-- List middleware that multiple routes depend on -->
_populated by scanner_

### Validation Rules
<!-- List validation logic that spans modules -->
_populated by scanner_

---

## Configuration Reference

Detailed module registry: `.prompt-expander/project.yaml`
Business rules and constraints: `.prompt-expander/constraints.yaml`
Change history: `.prompt-expander/changelog.md`

---
```

### Expected Output
A file `CLAUDE.md` in the project root containing:
- A header with placeholder project metadata
- An empty Quick Dependency Map table (with column headers, one placeholder row)
- Eight numbered Prompt Interpretation Rules (fully written, not placeholders)
- Structured Prompt Format section with the template
- Empty Cross-Cutting Concerns tables (with headers, placeholder rows)
- Configuration Reference section pointing to .prompt-expander/

### Quality Check
Read the created file back. Verify each of these:

1. The file exists at the project root (same level as package.json)
2. The Prompt Interpretation Rules section has exactly 8 numbered rules
3. Rules 1-8 are fully written text, not placeholders
4. Rule 2 contains the phrase "NEVER SILENTLY NARROW SCOPE"
5. Rule 4 references ".prompt-expander/constraints.yaml" by exact path
6. Rule 6 contains the CHANGE PLAN template format
7. The Quick Dependency Map table has these exact column headers: Module | Type | Depends On | Depended By | API Endpoints | Shared State
8. The Shared State table has these exact column headers: State Key | Description | Written By | Read By
9. The Configuration Reference section lists all three .prompt-expander/ files
10. No placeholder text has been auto-filled with guessed data — sections marked "populated by scanner" remain exactly as written

### Acceptance Gate 02
- [ ] CLAUDE.md exists at project root
- [ ] All 10 quality checks pass
- [ ] Maintainer has reviewed the prompt interpretation rules and confirmed they match the desired behavior
- [ ] No content has been prematurely populated

**Do not proceed to Step 03 until Gate 02 is passed.**

---
---

## STEP 03: project.yaml Schema Creation

### Prerequisite
- Gate 02 passed
- CLAUDE.md exists at project root

### Purpose
Create the `.prompt-expander/` directory and the `project.yaml` file with the schema structure and example data. The example data should be a REALISTIC representation of the project discovered in Step 01, but clearly marked as example content that the bootstrap scanner will replace.

### Action

Paste this exact prompt into Claude Code:

```
Create the directory .prompt-expander/ in the project root if it does not already exist.

Then create the file .prompt-expander/project.yaml with the following content.

IMPORTANT: Use the DISCOVERY REPORT from Step 01 to fill in the project metadata section with REAL data. The modules and dependencies sections should contain EXAMPLE entries based on what Step 01 discovered, clearly marked as examples that the bootstrap scanner will refine.

Use this exact structure:

# ============================================================
# Prompt Expander — Project Configuration
# Generated: [current ISO date]
# Last Scanned: [current ISO date]
# Maintainer: [ask if not known]
# 
# This file is the source of truth for the module registry
# and dependency map. It is read by:
#   - Claude Code (via CLAUDE.md reference)
#   - The Prompt Expander Skill App
#
# EDITING: Only the designated maintainer should modify this
# file. Changes should be committed through a pull request.
# ============================================================

# ── Project Metadata ──
# This section uses REAL data from the project.
project:
  name: "[REAL project name from discovery report]"
  path: "[REAL project path from discovery report]"
  version: "1.0.0"
  last_scanned: "[current ISO-8601 timestamp]"
  maintainer: "[ask maintainer name]"
  stack:
    frontend: "[REAL from discovery: framework and version]"
    backend: "[REAL from discovery: framework and version]"
    database: "[REAL from discovery: database and ORM]"
    additional:
      - "[REAL: other key dependencies found]"

# ── Module Registry ──
# Each module represents an independently identifiable unit
# of the codebase: a page, component, API route group,
# database model, service, utility, or middleware.
#
# FIELD REFERENCE:
#   id:            Unique kebab-case identifier (used in dependency references)
#   type:          One of: frontend-page, frontend-component, backend-route,
#                  backend-service, database-model, shared-util, middleware, config
#   name:          Human-readable display name
#   path:          Relative path from project root to the module's directory or primary file
#   files:         List of key files that belong to this module
#   description:   1-2 sentence description of what this module does
#   depends_on:    List of module IDs that this module imports from or calls
#   depended_by:   List of module IDs that import from or call this module
#   api_endpoints: API routes this module exposes (backend) or consumes (frontend)
#   state_keys:    Shared state keys this module reads from or writes to
#   tags:          Categorization tags for filtering
#
# EXAMPLE ENTRIES (based on discovery — scanner will refine):
modules:
  # ── Frontend Modules ──
  - id: "example-page-one"
    type: "frontend-page"
    name: "Example Page One"
    path: "src/pages/ExamplePageOne/"
    files:
      - "src/pages/ExamplePageOne/index.tsx"
      - "src/pages/ExamplePageOne/ExamplePageOne.tsx"
    description: "EXAMPLE — This entry will be replaced by the bootstrap scanner with actual module data."
    depends_on:
      - "example-api-route"
      - "shared-state-service"
    depended_by: []
    api_endpoints:
      - "GET /api/example"
    state_keys:
      - "exampleFilter"
    tags:
      - "frontend"
      - "page"

  # ── Backend Modules ──
  - id: "example-api-route"
    type: "backend-route"
    name: "Example API Route"
    path: "server/routes/example.ts"
    files:
      - "server/routes/example.ts"
      - "server/controllers/exampleController.ts"
    description: "EXAMPLE — This entry will be replaced by the bootstrap scanner with actual route data."
    depends_on:
      - "example-model"
    depended_by:
      - "example-page-one"
    api_endpoints:
      - "GET /api/example"
      - "POST /api/example"
    state_keys: []
    tags:
      - "backend"
      - "api"

  # ── Database Modules ──
  - id: "example-model"
    type: "database-model"
    name: "Example Model"
    path: "server/models/Example.ts"
    files:
      - "server/models/Example.ts"
      - "prisma/schema.prisma"
    description: "EXAMPLE — This entry will be replaced by the bootstrap scanner with actual model data."
    depends_on: []
    depended_by:
      - "example-api-route"
    api_endpoints: []
    state_keys: []
    tags:
      - "database"
      - "model"

  # ── Shared Modules ──
  - id: "shared-state-service"
    type: "shared-util"
    name: "Shared State Service"
    path: "src/state/"
    files:
      - "src/state/store.ts"
      - "src/state/filters.ts"
    description: "EXAMPLE — This entry will be replaced by the bootstrap scanner."
    depends_on: []
    depended_by:
      - "example-page-one"
    api_endpoints: []
    state_keys:
      - "exampleFilter"
      - "userSettings"
    tags:
      - "shared"
      - "state"

# ── Dependency Relationships ──
# Each entry describes one directional relationship between modules.
#
# FIELD REFERENCE:
#   from:          Source module ID
#   to:            Target module ID
#   relationship:  Plain language: "fetches from", "writes to", "shares state with",
#                  "imports from", "validates for", "authenticates via"
#   direction:     forward (from → to), backward (to → from), bidirectional
#   criticality:   high (shared data, must update together),
#                  medium (shared utility, should update together),
#                  low (shared type/style, nice to update together)
#   notes:         Why this relationship exists and what breaks if it's ignored
#
# EXAMPLE ENTRIES:
dependencies:
  - from: "example-page-one"
    to: "example-api-route"
    relationship: "fetches data from"
    direction: "forward"
    criticality: "high"
    notes: "EXAMPLE — Page renders data from this endpoint. If response shape changes, page breaks."

  - from: "example-api-route"
    to: "example-model"
    relationship: "queries"
    direction: "forward"
    criticality: "high"
    notes: "EXAMPLE — Route handler reads/writes this model. Schema changes require route updates."

  - from: "example-page-one"
    to: "shared-state-service"
    relationship: "reads state from"
    direction: "forward"
    criticality: "high"
    notes: "EXAMPLE — Page consumes shared filter state. If filter shape changes, page must adapt."

# ── Shared State Map ──
# Lists every piece of state that is read or written by more than one module.
# This is the most common source of cross-cutting bugs.
#
# FIELD REFERENCE:
#   key:          State identifier (Redux slice name, Context key, store key)
#   description:  What this state represents in business terms
#   producers:    Module IDs that WRITE/SET this state
#   consumers:    Module IDs that READ/USE this state
#   scope:        global (app-wide), page (page-level), component (component-level)
#
# EXAMPLE ENTRIES:
shared_state:
  - key: "exampleFilter"
    description: "EXAMPLE — Active filter selections that control which data is displayed"
    producers:
      - "shared-state-service"
    consumers:
      - "example-page-one"
    scope: "global"
```

After creating the file, read it back and confirm it is valid YAML by running:
```
cat .prompt-expander/project.yaml
```
```

### Expected Output
1. Directory `.prompt-expander/` exists
2. File `.prompt-expander/project.yaml` exists with:
   - Comment header with generation date and maintainer
   - Project metadata section with REAL data from discovery
   - Modules section with 4 example entries (frontend, backend, model, shared)
   - Dependencies section with 3 example relationships
   - Shared state section with 1 example entry
   - All example entries clearly marked with "EXAMPLE —" prefix in descriptions
   - All field reference comments present

### Quality Check
Read the file back and verify:

1. The file parses as valid YAML (no syntax errors)
2. Project metadata uses REAL data from Step 01 discovery report, not placeholder text
3. Every module entry has ALL fields present (id, type, name, path, files, description, depends_on, depended_by, api_endpoints, state_keys, tags) — no fields are missing
4. Every dependency entry has ALL fields present (from, to, relationship, direction, criticality, notes)
5. Every shared_state entry has ALL fields present (key, description, producers, consumers, scope)
6. All module IDs referenced in `depends_on`, `depended_by`, and dependency `from`/`to` fields exist in the modules list
7. All state keys referenced in module `state_keys` fields exist in the shared_state list
8. Example entries are clearly marked — no ambiguity about what is real vs example
9. Field reference comments are present and explain every field
10. The comment header includes the maintainer name

### Acceptance Gate 03
- [ ] .prompt-expander/ directory exists
- [ ] project.yaml exists and parses as valid YAML
- [ ] All 10 quality checks pass
- [ ] Maintainer confirms the schema structure captures their project's needs
- [ ] No missing fields in any entry type

**Do not proceed to Step 04 until Gate 03 is passed.**

---
---

## STEP 04: constraints.yaml Schema Creation

### Prerequisite
- Gate 03 passed
- .prompt-expander/project.yaml exists

### Purpose
Create the constraints.yaml file with schema structure and example entries covering all four constraint types (architectural, business, client, convention).

### Action

Paste this exact prompt into Claude Code:

```
Create the file .prompt-expander/constraints.yaml with the following content.

IMPORTANT: Include example constraints that are REALISTIC for this project type, clearly marked as examples. Include at least 2 entries per constraint type (8 total minimum).

Use this exact structure:

# ============================================================
# Prompt Expander — Constraints Configuration
# Generated: [current ISO date]
# 
# Constraints are rules that must be preserved during changes.
# Claude Code checks these before and after modifications.
#
# TYPES:
#   architectural — System design decisions (shared state, middleware, patterns)
#   business      — Business logic rules (validation, calculations, workflows)  
#   client        — Client-specific requirements (UI behavior, data handling)
#   convention    — Code conventions (naming, error handling, patterns)
#
# SEVERITY:
#   breaking — Violating this WILL cause bugs or system failure
#   warning  — Violating this MAY cause issues, requires justification
#   info     — Best practice, can be overridden with reason
# ============================================================

constraints:

  # ── Architectural Constraints ──
  
  - id: "example-shared-state-sync"
    type: "architectural"
    rule: "EXAMPLE — When any module modifies shared state, ALL consumers of that state must be verified. Do not assume consumers handle state changes gracefully."
    affects:
      - "shared-state-service"
    severity: "breaking"
    source: "Architecture decision"
    added: "[current ISO date]"

  - id: "example-api-middleware"
    type: "architectural"
    rule: "EXAMPLE — All API routes must pass through the authentication and error handling middleware chain. Never create routes that bypass middleware."
    affects:
      - "example-api-route"
    severity: "breaking"
    source: "Architecture decision"
    added: "[current ISO date]"

  # ── Business Constraints ──
  
  - id: "example-data-validation"
    type: "business"
    rule: "EXAMPLE — Input validation must happen on BOTH frontend (for UX) and backend (for security). Frontend validation alone is never sufficient."
    affects:
      - "example-page-one"
      - "example-api-route"
    severity: "breaking"
    source: "Security review"
    added: "[current ISO date]"

  - id: "example-calculation-server-side"
    type: "business"
    rule: "EXAMPLE — All statistical calculations and aggregations must be performed server-side, not in the frontend. Frontend receives pre-calculated results only."
    affects:
      - "example-api-route"
      - "example-page-one"
    severity: "warning"
    source: "Performance decision"
    added: "[current ISO date]"

  # ── Client Constraints ──
  
  - id: "example-realtime-updates"
    type: "client"
    rule: "EXAMPLE — The monitoring view must show real-time updates without requiring manual page refresh. WebSocket or SSE is required, not polling."
    affects: []
    severity: "warning"
    source: "Client requirement — Sprint 2"
    added: "[current ISO date]"

  - id: "example-export-format"
    type: "client"
    rule: "EXAMPLE — Export functionality must support both CSV and PDF formats. Excel format is nice-to-have but not required."
    affects: []
    severity: "info"
    source: "Client requirement — Sprint 1"
    added: "[current ISO date]"

  # ── Convention Constraints ──
  
  - id: "example-error-pattern"
    type: "convention"
    rule: "EXAMPLE — Error responses must use the standard error shape: { error: { code: string, message: string, details?: object } }. Do not return raw error strings or stack traces to the frontend."
    affects:
      - "example-api-route"
    severity: "breaking"
    source: "Code convention"
    added: "[current ISO date]"

  - id: "example-naming-convention"
    type: "convention"
    rule: "EXAMPLE — API endpoints use kebab-case (/api/stress-results). Database tables use snake_case (test_runs). TypeScript types use PascalCase (TestRun). Variables use camelCase (testRun)."
    affects: []
    severity: "info"
    source: "Code convention"
    added: "[current ISO date]"

After creating, read it back and confirm valid YAML:
```
cat .prompt-expander/constraints.yaml
```
```

### Expected Output
File `.prompt-expander/constraints.yaml` with:
- Comment header with type and severity reference
- 8 example constraint entries (2 per type)
- All entries clearly marked with "EXAMPLE —" prefix
- All fields present on every entry

### Quality Check
Read the file back and verify:

1. Valid YAML syntax
2. Exactly 8 constraint entries (minimum)
3. At least 2 entries with type: "architectural"
4. At least 2 entries with type: "business"
5. At least 2 entries with type: "client"
6. At least 2 entries with type: "convention"
7. Every entry has ALL fields: id, type, rule, affects, severity, source, added
8. Every `id` is unique
9. Every `type` is one of: architectural, business, client, convention
10. Every `severity` is one of: breaking, warning, info
11. All entries clearly marked as examples
12. The `affects` field references module IDs from project.yaml (or is empty for project-wide rules)

### Acceptance Gate 04
- [ ] constraints.yaml exists in .prompt-expander/
- [ ] Valid YAML
- [ ] All 12 quality checks pass
- [ ] Maintainer confirms the constraint categories are comprehensive enough

**Do not proceed to Step 05 until Gate 04 is passed.**

---
---

## STEP 05: changelog.md Template Creation

### Prerequisite
- Gate 04 passed

### Purpose
Create the changelog template with format instructions and an initial entry.

### Action

Paste this exact prompt into Claude Code:

```
Create the file .prompt-expander/changelog.md with the following content:

# Prompt Expander — Change Log

> This file tracks significant changes to the project architecture,
> module dependencies, and constraints. It is maintained by the project
> maintainer and helps the Prompt Expander understand recent context.
>
> **Format:** Each entry uses the date as a header, followed by
> categorized changes using these prefixes:
> - **Added:** New modules, endpoints, or features
> - **Modified:** Changes to existing modules or dependencies
> - **Removed:** Deleted modules or deprecated features
> - **Constraint:** New or changed business rules
> - **Impact:** Which other modules were affected by this change
> - **Decision:** Architectural decisions and their rationale

---

## [current date]

- **Added:** Prompt Expander configuration initialized
- **Added:** CLAUDE.md created with prompt interpretation rules
- **Added:** .prompt-expander/project.yaml with module registry schema
- **Added:** .prompt-expander/constraints.yaml with constraint schema
- **Decision:** Using file-based configuration approach (YAML + Markdown) for zero-installation setup
- **Decision:** Single maintainer model for configuration governance

---

<!-- Template for new entries:

## YYYY-MM-DD

- **Added:** [description]
- **Modified:** [what changed] — [module IDs affected]
- **Removed:** [what was removed]
- **Constraint:** [new rule or changed rule]
- **Impact:** [which modules were affected and how]
- **Decision:** [what was decided and why]

-->

After creating, read it back:
```
cat .prompt-expander/changelog.md
```
```

### Expected Output
File `.prompt-expander/changelog.md` with:
- Header with format instructions
- An initial entry dated today
- A template comment block at the bottom

### Quality Check
1. File exists at .prompt-expander/changelog.md
2. Format instructions explain all six prefixes (Added, Modified, Removed, Constraint, Impact, Decision)
3. Initial entry uses today's date
4. Initial entry records the creation of all four config files
5. Template comment block is present at the bottom
6. The file is valid Markdown

### Acceptance Gate 05
- [ ] changelog.md exists
- [ ] All 6 quality checks pass
- [ ] Maintainer confirms the format is clear

**Do not proceed to Step 06 until Gate 05 is passed.**

---
---

## STEP 06: Bootstrap Scanner — Phase A (Directory Scan)

### Prerequisite
- Gate 05 passed
- All template files exist (.prompt-expander/ directory with project.yaml, constraints.yaml, changelog.md, and CLAUDE.md at root)

### Purpose
Write Phase A of the bootstrap scanner prompt — the directory and code scanning logic. This is the most critical and complex piece. It must produce SPECIFIC commands for the target tech stack identified in Step 01.

### Action

Paste this exact prompt into Claude Code:

```
I need you to write Phase A of the bootstrap scanner prompt. This is a prompt that will be pasted into a FRESH Claude Code session to auto-scan a project and populate the .prompt-expander/ config files.

IMPORTANT CONTEXT:
- The target project uses: [INSERT REAL TECH STACK FROM STEP 01]
- The frontend is in: [INSERT REAL FRONTEND DIRECTORY FROM STEP 01]
- The backend is in: [INSERT REAL BACKEND DIRECTORY FROM STEP 01]
- The database models are in: [INSERT REAL MODEL LOCATION FROM STEP 01]

Phase A must produce EXACT commands — not general instructions — tailored to THIS tech stack. For example:
- If the frontend uses React Router, the command to find routes must grep for "createBrowserRouter" or "Route"
- If the backend uses Express, the command to find routes must grep for "router.get", "router.post", "app.get"
- If the database uses Prisma, the command to find models must read "prisma/schema.prisma"

Write Phase A as a single prompt block that:

1. FINDS ALL FRONTEND PAGES/ROUTES
   - Exact grep/find command for this framework's routing pattern
   - For each route found: read the file, extract component name, file path
   - Output format: JSON array of { route_path, component_file, component_name }

2. FINDS ALL FRONTEND COMPONENTS
   - Exact find command to locate component directories/files
   - Criteria: files that export React components (or Vue components, etc.)
   - Exclude: test files, story files, style-only files
   - Output format: JSON array of { id, name, path, files }

3. FINDS ALL API ROUTES/ENDPOINTS
   - Exact grep command for this backend's route registration pattern
   - For each route: extract HTTP method, path, handler file
   - Output format: JSON array of { method, path, handler_file, handler_function }

4. FINDS ALL DATABASE MODELS
   - Exact command to locate model definitions for this ORM
   - For each model: extract model name, fields, relationships
   - Output format: JSON array of { model_name, file_path, fields, relationships }

5. FINDS ALL MIDDLEWARE
   - Exact grep command for middleware registration
   - Output format: JSON array of { name, file_path, applies_to }

6. MAPS IMPORTS/DEPENDENCIES
   - For each file found in steps 1-5, parse its import statements
   - Command: for each file, grep for import/require statements
   - Build an adjacency list: { file_A imports from: [file_B, file_C] }
   - Aggregate file-level imports to module-level dependencies

7. IDENTIFIES SHARED STATE
   - Exact grep/find command for this project's state management pattern
   - If Redux: find store slices, find useSelector/useDispatch usage
   - If Context: find createContext, find useContext usage
   - If Zustand/Jotai/other: find store definitions, find usage
   - For each state key: which files write it, which files read it

8. FINDS API CALL PATTERNS IN FRONTEND
   - Exact grep command for HTTP client usage (fetch, axios, useSWR, useQuery, etc.)
   - For each API call: extract the endpoint URL and the file making the call
   - This connects frontend components to backend routes

The output of Phase A must be a STRUCTURED INTERMEDIATE REPORT in JSON format that Phase C will convert to project.yaml. The report shape:

{
  "scan_date": "ISO timestamp",
  "tech_stack": { ... },
  "frontend_pages": [ ... ],
  "frontend_components": [ ... ],
  "api_routes": [ ... ],
  "database_models": [ ... ],
  "middleware": [ ... ],
  "import_map": { "file_path": ["imported_file_1", "imported_file_2"] },
  "shared_state": [ ... ],
  "api_calls": [ { "frontend_file": "...", "endpoint": "...", "method": "..." } ]
}

Save this Phase A prompt to: .prompt-expander/bootstrap/phase-a-scan.md

CRITICAL: Every command must be EXACT and RUNNABLE. No pseudocode. No "look for the routing file." The command must specify the exact grep pattern, the exact directory, and the exact output format.
```

### Expected Output
A file `.prompt-expander/bootstrap/phase-a-scan.md` containing:
- A complete, paste-ready prompt for Claude Code
- Commands tailored to the specific tech stack
- Exact grep/find patterns (not generic instructions)
- Defined JSON output format for the intermediate report

### Quality Check
1. Every command in the prompt is a real shell command that would execute without errors
2. The grep patterns are correct for the identified tech stack (e.g., "createBrowserRouter" for React Router v6, "Route" for older React Router)
3. The find commands exclude node_modules, dist, build, .next
4. Each section (1-8) produces output in the defined JSON format
5. The intermediate report JSON shape includes all 9 sections
6. No section uses vague instructions like "look for" or "find the" — every instruction is a specific command
7. The prompt references actual directories from the discovery report, not generic paths

### Acceptance Gate 06
- [ ] phase-a-scan.md exists in .prompt-expander/bootstrap/
- [ ] All 7 quality checks pass
- [ ] Maintainer confirms the grep patterns match the project's actual coding patterns
- [ ] At least one command from each section (1-8) has been manually tested against the codebase to confirm it returns results

**Do not proceed to Step 07 until Gate 06 is passed.**

---
---

## STEP 07: Bootstrap Scanner — Phase B (AI Enrichment)

### Prerequisite
- Gate 06 passed
- Phase A prompt exists and is verified

### Purpose
Write Phase B — the prompt that reads existing documentation and extracts constraints and architectural decisions that code scanning alone cannot find.

### Action

Paste this exact prompt into Claude Code:

```
Write Phase B of the bootstrap scanner prompt. This phase runs AFTER Phase A and reads the project's existing documentation to extract business rules, architectural decisions, and constraints.

Phase B must:

1. READ EXISTING CLAUDE.md
   If CLAUDE.md exists and has content beyond the template we created:
   - Extract every statement that describes a rule, constraint, or convention
   - For each extracted rule, classify it as: architectural, business, client, or convention
   - Record the exact text and its location in the file

2. READ README.md
   - Extract project description (for the project overview)
   - Extract setup instructions (to understand deployment constraints)
   - Extract any "Important Notes" or "Conventions" sections

3. READ DOCUMENTATION DIRECTORY
   For each markdown file in docs/, specs/, documentation/:
   - Read the file
   - Extract any statements that contain words like: "must", "always", "never", "required",
     "constraint", "rule", "convention", "important", "critical", "ensure"
   - For each extracted statement, classify and record

4. READ CODE COMMENTS
   For each file discovered in Phase A:
   - Extract file-level comments (first comment block in the file)
   - Extract TODO/FIXME/HACK/NOTE comments
   - Grep for: // IMPORTANT, // CONSTRAINT, // RULE, // CONVENTION, // NOTE
   Run: grep -rn "// IMPORTANT\|// CONSTRAINT\|// RULE\|// CONVENTION\|// NOTE\|// TODO\|// FIXME\|// HACK" [source directories] | grep -v node_modules

5. ANALYZE PATTERNS
   From the Phase A scan results:
   - Identify if there's a centralized error handling pattern (middleware)
   - Identify the authentication flow (which routes require auth)
   - Identify the validation approach (Joi, Zod, yup, custom)
   - Identify the testing pattern (test file locations, naming conventions)

6. PRODUCE ENRICHMENT REPORT
   Output in this exact format:

   === ENRICHMENT REPORT ===

   EXTRACTED CONSTRAINTS:
   [numbered list, each with:]
   N. "[exact text of the constraint]"
      Type: [architectural / business / client / convention]
      Severity: [breaking / warning / info]
      Source: [file path and line number]
      Affects: [module IDs from Phase A, or "project-wide"]

   EXTRACTED PATTERNS:
   Error handling: [description]
   Authentication: [description]
   Validation: [description]
   Testing: [description]

   ARCHITECTURAL DECISIONS FOUND:
   [numbered list of decisions with rationale]

   AMBIGUITIES REQUIRING MAINTAINER INPUT:
   [numbered list of questions]

   === END ENRICHMENT REPORT ===

7. WAIT FOR MAINTAINER REVIEW
   Present the enrichment report.
   Ask the maintainer:
   - "Are these constraints accurate?"
   - "Are there any constraints I missed?"
   - "Should any of these be higher or lower severity?"
   Do NOT proceed until the maintainer confirms.

Save this Phase B prompt to: .prompt-expander/bootstrap/phase-b-enrich.md
```

### Expected Output
File `.prompt-expander/bootstrap/phase-b-enrich.md` containing the Phase B prompt.

### Quality Check
1. Phase B references Phase A results (uses discovered file paths, module IDs)
2. The grep command in section 4 is exact and runnable
3. The enrichment report format includes all sections: constraints, patterns, decisions, ambiguities
4. Section 7 explicitly pauses for maintainer review before proceeding
5. The constraint classification matches the types defined in constraints.yaml

### Acceptance Gate 07
- [ ] phase-b-enrich.md exists
- [ ] All 5 quality checks pass
- [ ] Maintainer confirms the documentation locations are correct for their project

**Do not proceed to Step 08 until Gate 07 is passed.**

---
---

## STEP 08: Bootstrap Scanner — Phase C (Config Generation) + Assembly

### Prerequisite
- Gate 07 passed
- Phase A and Phase B prompts exist

### Purpose
Write Phase C (config file generation from scan results) and assemble the complete bootstrap scanner as a single paste-ready prompt.

### Action

Paste this exact prompt into Claude Code:

```
Write Phase C of the bootstrap scanner prompt, then ASSEMBLE all three phases (A + B + C) into a single complete prompt.

Phase C must:

1. CONVERT PHASE A SCAN RESULTS TO project.yaml FORMAT
   - Take each frontend page/component and create a module entry
   - Take each API route group and create a module entry
   - Take each database model and create a module entry
   - Take each middleware and create a module entry
   - Aggregate the import map into module-level dependencies
   - Map API calls to connect frontend modules to backend modules
   - Populate shared_state from state analysis

   For each module, generate:
   - id: kebab-case from the component/route/model name
   - type: inferred from file location and content
   - name: human-readable from the original name
   - path: relative path from project root
   - files: list of files belonging to this module
   - description: generated from code structure and comments
   - depends_on: from import analysis
   - depended_by: reverse of depends_on
   - api_endpoints: from route analysis (backend) or API call analysis (frontend)
   - state_keys: from shared state analysis
   - tags: generated from type and location

2. CONVERT PHASE B ENRICHMENT TO constraints.yaml FORMAT
   - Take each extracted constraint and create an entry
   - Use the maintainer-confirmed severity and type
   - Map affects to module IDs generated in step 1

3. UPDATE CLAUDE.md
   - Fill in the Project Overview section with real project data
   - Populate the Quick Dependency Map table with actual modules
   - Populate the Cross-Cutting Concerns section with actual shared state, middleware, validation
   - Preserve the Prompt Interpretation Rules (do not modify)
   - Preserve the Structured Prompt Format (do not modify)

4. UPDATE changelog.md
   Add an entry recording:
   - Date of scan
   - Number of modules discovered
   - Number of dependencies mapped
   - Number of constraints extracted
   - Coverage percentage

5. RUN COVERAGE CHECK
   Count:
   - Total source files found in Phase A
   - Files mapped to at least one module
   - Coverage = mapped / total * 100
   
   List any unmapped files.
   List any modules with no dependencies (potential islands).
   
   Present coverage report to maintainer.

6. WRITE ALL FILES
   Write the following files (overwriting the example content):
   - .prompt-expander/project.yaml (FULL content, not examples)
   - .prompt-expander/constraints.yaml (FULL content, not examples)
   - .prompt-expander/changelog.md (APPEND new entry)
   - CLAUDE.md (UPDATE populated sections, preserve rules)

7. FINAL VERIFICATION
   Read back each file and confirm:
   - project.yaml: valid YAML, all module IDs unique, all dependency references valid
   - constraints.yaml: valid YAML, all constraint IDs unique, affects reference valid module IDs
   - CLAUDE.md: Quick Dependency Map populated, Cross-Cutting Concerns populated, Rules intact
   - changelog.md: new entry present with correct counts

Now ASSEMBLE the complete bootstrap scanner by combining Phase A, Phase B, and Phase C into a single prompt. Save to:
  .prompt-expander/bootstrap/full-scanner.md

The assembled prompt must:
- Be a single, contiguous prompt block that can be pasted into Claude Code in one go
- Include Phase A, Phase B, and Phase C in sequence
- Include the pause point after Phase B (maintainer review)
- Include all grep/find commands from Phase A
- Include all output format specifications
- Include the final verification step
- Begin with: "I am going to scan this project and generate the Prompt Expander configuration. I will work through three phases and pause for your review after Phase B."
```

### Expected Output
1. File `.prompt-expander/bootstrap/phase-c-generate.md` — Phase C prompt
2. File `.prompt-expander/bootstrap/full-scanner.md` — Complete assembled scanner

### Quality Check
1. full-scanner.md contains all three phases in correct order (A → B → C)
2. Phase A commands are exact and tech-stack-specific
3. Phase B enrichment report format is complete
4. Phase B ends with explicit maintainer review pause
5. Phase C references the output formats from Phase A and B
6. Phase C file-writing step lists all four target files
7. Phase C verification step checks all four files
8. The assembled prompt begins with the required opening sentence
9. The assembled prompt is a single contiguous block (no "paste this next" breaks, EXCEPT the Phase B review pause)

### Acceptance Gate 08
- [ ] phase-c-generate.md exists
- [ ] full-scanner.md exists
- [ ] All 9 quality checks pass
- [ ] Maintainer has read the full assembled scanner and confirmed it covers their project

**Do not proceed to Step 09 until Gate 08 is passed.**

---
---

## STEPS 09-15: Skill App and Governance

Steps 09 through 15 cover the Skill App build (React) and governance templates. They follow the same vertical pattern: prerequisite → action → expected output → quality check → acceptance gate.

**These steps will be detailed in a separate document AFTER Gates 01-08 are passed**, because:

1. Steps 01-08 produce the foundation (config files + scanner) that the Skill App depends on
2. The Skill App design may need adjustment based on what the actual scanner discovers about the project
3. Quality-first means we validate the foundation before building on top of it

**Summary of Steps 09-15:**

- **Step 09:** Skill App state architecture + YAML config parser
  - Parse project.yaml and constraints.yaml in the browser
  - Handle missing fields, validation, error display
  
- **Step 10:** Expansion engine with Anthropic API
  - System prompt construction from parsed config
  - Response parsing into structured expansion result
  - Test with 5 predefined short prompts, compare output to expected

- **Step 11:** Dependency graph visualization
  - D3 force-directed graph from parsed module data
  - Node coloring by type, edge styling by criticality
  - Click interaction to highlight dependency chains

- **Step 12:** Team Mode complete UI
  - Project selector, prompt input, expansion display, graph, copy button
  - End-to-end workflow: load config → type prompt → see expansion → copy

- **Step 13:** Maintainer Mode complete UI
  - Module editor, dependency editor, constraint manager
  - Config export as downloadable YAML
  - Scanner prompt generator

- **Step 14:** Governance templates
  - CODEOWNERS file
  - OWNER file
  - Branch protection setup guide
  - Team onboarding guide

- **Step 15:** Integration verification
  - Run 5 test scenarios from Project Plan
  - Validate Tier 1, Tier 2, and Tier 3 all produce correct scope
  - Fix any issues found

- **Step 16:** Auto-Sync Script + PostToolUse Hook
  - Python sync script that scans codebase and updates project.yaml
  - Generates data.js for browser auto-load
  - Shell hook that triggers on structural file changes
  - Registered in .claude/settings.local.json
  - Modes: --scan (full), default (data.js only), --dry (preview)

- **Step 17:** Skill App Connection Mode Upgrade
  - Auto-detect data.js on first load
  - Connection mode splash: "Auto-connect" vs "Manual paste"
  - Persistent Settings panel to switch modes at any time
  - Status indicator: Auto-connected / Manual / Disconnected
  - Re-sync button to reload data.js without page refresh

---

## Appendix: Gate Summary

| Gate | What It Validates | Blocks |
|------|-------------------|--------|
| Gate 01 | Project discovery report is accurate | Steps 02-17 |
| Gate 02 | CLAUDE.md template structure is correct | Steps 03-17 |
| Gate 03 | project.yaml schema is complete and valid | Steps 04-17 |
| Gate 04 | constraints.yaml schema is complete and valid | Steps 05-17 |
| Gate 05 | changelog.md template is correct | Steps 06-17 |
| Gate 06 | Phase A scanner commands are exact and tested | Steps 07-17 |
| Gate 07 | Phase B enrichment prompt is complete | Steps 08-17 |
| Gate 08 | Full scanner is assembled and verified | Steps 09-17 |
| Gate 09 | Config parser handles all formats | Steps 10-17 |
| Gate 10 | Expansion engine produces correct output | Steps 11-17 |
| Gate 11 | Dependency graph renders correctly | Steps 12-17 |
| Gate 12 | Team Mode workflow is functional | Steps 13-17 |
| Gate 13 | Maintainer Mode workflow is functional | Steps 14-17 |
| Gate 14 | Governance files are complete | Steps 15-17 |
| Gate 15 | System works end-to-end | Steps 16-17 |
| Gate 16 | Auto-sync script scans correctly and hook triggers | Step 17 |
| Gate 17 | Skill App auto-detects and offers connection modes | Release |

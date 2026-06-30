# Prompt Expander — Build Plan

**Version:** 1.0  
**Date:** June 26, 2026  
**Author:** Narasimha / Claude  
**Status:** Draft — Awaiting Review

---

## 1. Build Sequence Overview

The build follows a bottom-up approach: foundation files first, then the scanner that generates them, then the app that reads them, then the governance that protects them.

```
Step 1 ──→ CLAUDE.md Template
Step 2 ──→ project.yaml Schema + Example
Step 3 ──→ constraints.yaml Schema + Example
Step 4 ──→ changelog.md Template
Step 5 ──→ Bootstrap Scanner Prompt (Phase A: Directory Scan)
Step 6 ──→ Bootstrap Scanner Prompt (Phase B: AI Enrichment)
Step 7 ──→ Bootstrap Scanner Prompt (Phase C: Config Generation)
Step 8 ──→ Skill App — Config Loader + Project Selector
Step 9 ──→ Skill App — Expansion Engine (API Integration)
Step 10 ──→ Skill App — Dependency Graph Visualization
Step 11 ──→ Skill App — Team Mode UI (Prompt Input → Expansion Output)
Step 12 ──→ Skill App — Maintainer Mode UI (Config Editor)
Step 13 ──→ Governance Templates (CODEOWNERS, OWNER, Guide)
Step 14 ──→ Integration Test on Stress Test Project
```

---

## 2. Detailed Build Steps

### Step 1: CLAUDE.md Template

**What:** A markdown template that any project can adopt. Claude Code reads this automatically.

**File:** `templates/CLAUDE.md`

**Sections to build:**
1. Project header block (name, stack, description)
2. Quick dependency map (table format: Module → API → Model → Shared State)
3. Prompt interpretation rules (numbered instructions for Claude Code)
4. Cross-cutting concerns list (shared state, middleware, validation)
5. Change protocol (how Claude Code should handle different change types)
6. Reference pointer to `.prompt-expander/` for detailed config

**Key design decisions:**
- Table format for dependency map (compact, scannable)
- Numbered rules for interpretation (Claude Code follows ordered instructions well)
- Explicit "ALWAYS check" and "NEVER assume" language in rules

**Validation:** Paste into a fresh Claude Code session, type a short prompt, confirm it references the dependency map in its response.

---

### Step 2: project.yaml Schema + Example

**What:** The full module registry and dependency graph schema, plus a populated example for a hypothetical stress test project.

**File:** `templates/.prompt-expander/project.yaml`

**Sections to build:**
1. Project metadata block (name, path, version, stack, last_scanned)
2. Modules array with all field types (id, type enum, name, path, files, description, depends_on, depended_by, api_endpoints, state_keys, tags)
3. Dependencies array with relationship details (from, to, relationship, direction, criticality, notes)
4. Shared state map (key, description, producers, consumers, scope)

**Example data:** Populate with a realistic stress test project structure:
- Frontend: 5-6 tabs/pages (Config, Results, Export, Monitor, Compare, Settings)
- Backend: 4-5 API route groups
- Models: 3-4 database models
- Shared: 2-3 shared state keys (filters, auth, settings)
- Dependencies: 15-20 relationships

**Validation:** YAML lint check, all module IDs referenced in dependencies exist in modules array.

---

### Step 3: constraints.yaml Schema + Example

**What:** Business rules and architectural invariants schema plus example entries.

**File:** `templates/.prompt-expander/constraints.yaml`

**Sections to build:**
1. Constraints array with all fields (id, type enum, rule, affects, severity, source, added)
2. 8-10 example constraints covering each type:
   - Architectural: shared state rules, middleware requirements
   - Business: client requirements, data validation rules
   - Convention: code style, naming, error handling patterns
   - Client: specific client requests that shaped the architecture

**Validation:** All module IDs in `affects` arrays exist in project.yaml modules.

---

### Step 4: changelog.md Template

**What:** Rolling change log format.

**File:** `templates/.prompt-expander/changelog.md`

**Sections to build:**
1. Header with format instructions
2. Entry template (date, action verb, module affected, impact, constraint changes)
3. 3-4 example entries showing different change types

**Validation:** Readable, consistent format.

---

### Step 5: Bootstrap Scanner — Phase A (Directory Scan)

**What:** The first section of the Claude Code prompt that scans the codebase.

**File:** `bootstrap/scanner-prompt.md` (Section 1)

**Instructions to generate:**
1. Read `package.json` or equivalent to identify stack and dependencies
2. Walk `src/` (or equivalent frontend directory):
   - Identify pages/routes from router config
   - Identify components from directory structure
   - Catalog shared utilities
3. Walk `server/` (or equivalent backend directory):
   - Identify API routes from router/controller files
   - Identify models from model/schema directory
   - Identify middleware
4. Parse import statements across all files:
   - Build adjacency list of file-to-file dependencies
   - Aggregate to module-to-module dependencies
5. Identify shared state:
   - Look for Redux stores, Context providers, global state managers
   - Map which components consume which state keys

**Output format:** Raw JSON intermediate format that Phase C converts to YAML.

**Key technical considerations:**
- Scanner must handle multiple framework conventions (React, Next.js, Vue, Angular for frontend; Express, Fastify, Django, Flask for backend)
- Import parsing should handle: ES6 imports, CommonJS require, dynamic imports
- Must handle TypeScript and JavaScript interchangeably
- Should skip node_modules, dist, build directories

---

### Step 6: Bootstrap Scanner — Phase B (AI Enrichment)

**What:** The second section that reads docs and extracts constraints.

**File:** `bootstrap/scanner-prompt.md` (Section 2)

**Instructions to generate:**
1. Read CLAUDE.md if it exists — extract any existing architectural notes
2. Read README.md — extract project description and setup notes
3. Read any files in `docs/` or `specs/` directory
4. Read significant inline comments (file-level JSDoc, module docstrings)
5. For each discovered relationship, classify its criticality:
   - High: shared data source, shared state, middleware chain
   - Medium: utility function dependency, configuration sharing
   - Low: style sharing, type importing
6. Present findings to maintainer as a structured summary:
   - "I found N modules, M dependencies, K potential constraints"
   - List each constraint found with source attribution
   - List any ambiguities requiring human decision

---

### Step 7: Bootstrap Scanner — Phase C (Config Generation)

**What:** The third section that generates the final config files.

**File:** `bootstrap/scanner-prompt.md` (Section 3)

**Instructions to generate:**
1. Convert raw scan data into project.yaml format
2. Generate constraints.yaml from enrichment findings
3. Initialize changelog.md with bootstrap entry
4. Generate CLAUDE.md quick dependency map from project.yaml
5. Run coverage check:
   - Count files mapped to modules vs total source files
   - Report coverage percentage
   - List unmapped files
6. Present final output for review before writing files

---

### Step 8: Skill App — Config Loader + Project Selector

**What:** The foundation of the React app — loading and parsing project configs.

**Technical approach:**
- React component with `useReducer` for state management
- YAML parsing via a lightweight parser (manual since js-yaml not available in artifacts — or use JSON alternative)
- Project selector dropdown (for multi-project support)
- Config upload via textarea paste (primary) and file upload (secondary)
- Validate parsed config against expected schema
- Store parsed config in React state

**State shape:**
```javascript
{
  projects: [
    {
      name: string,
      config: ParsedProjectYaml,
      constraints: ParsedConstraintsYaml,
      loaded: boolean
    }
  ],
  activeProject: string | null,
  mode: 'team' | 'maintainer',
  expansion: {
    input: string,
    result: ExpandedPrompt | null,
    loading: boolean,
    error: string | null
  }
}
```

---

### Step 9: Skill App — Expansion Engine

**What:** The core logic that takes a short prompt and expands it.

**Technical approach:**
- Anthropic API call with system prompt containing:
  - Full project.yaml content
  - Full constraints.yaml content
  - Expansion template instructions
- User message containing the short prompt
- Response parsing: extract intent, affected modules, dependency chain, constraints, checklist
- Use JSON response format for structured output

**API prompt design:**

System prompt instructs the model to:
1. Identify the change type (UI, API, data model, bug fix, refactor, feature)
2. Extract mentioned entities and map to module IDs from the config
3. Walk the dependency graph from identified modules outward
4. Check each traversed module against constraints
5. Select the appropriate expansion template
6. Generate the full expanded prompt
7. Return as structured JSON

**Error handling:**
- API timeout: show retry option
- No matching modules: suggest closest matches
- Empty dependency chain: flag as potentially incomplete config

---

### Step 10: Skill App — Dependency Graph Visualization

**What:** Interactive visual representation of the project's module dependencies.

**Technical approach:**
- Use `d3` (available in artifacts) for force-directed graph layout
- Nodes represent modules, colored by type:
  - Blue: frontend components
  - Green: backend routes
  - Orange: database models
  - Purple: shared utilities
  - Gray: middleware/config
- Edges represent dependencies, styled by criticality:
  - Thick red: high criticality
  - Medium yellow: medium criticality
  - Thin gray: low criticality
- Interaction: click a node to highlight its dependency chain
- Expansion integration: after expansion, highlight affected nodes in red

**Layout:**
- Left-to-right flow (frontend → backend → database)
- Cluster by module type
- Zoom and pan support

---

### Step 11: Skill App — Team Mode UI

**What:** The interface for team members to expand prompts.

**Layout:**
```
┌─────────────────────────────────────────────────┐
│  [Project Selector ▼]         [Team | Maintainer]│
├─────────────────────────────────────────────────┤
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │  Type your short prompt...                │   │
│  │                                           │   │
│  │  [Expand Prompt]                          │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │  EXPANDED PROMPT                     [Copy]│  │
│  │                                           │   │
│  │  Intent: UI Enhancement                   │   │
│  │  Primary: ResultsTab                      │   │
│  │                                           │   │
│  │  Scope:                                   │   │
│  │  1. ResultsTab → add percentile charts    │   │
│  │  2. /api/stress-results → add percentile  │   │
│  │     fields to response                    │   │
│  │  3. TestRun model → verify schema         │   │
│  │                                           │   │
│  │  Verify:                                  │   │
│  │  - ExportTab (shares API endpoint)        │   │
│  │  - Dashboard filters (shared state)       │   │
│  │                                           │   │
│  │  Constraints:                             │   │
│  │  ⚠ "shared-filters" — changes to filter   │   │
│  │    logic must update all consumers        │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │  IMPACT GRAPH                             │   │
│  │  [Interactive dependency visualization]   │   │
│  │  Affected nodes highlighted               │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
├─────────────────────────────────────────────────┤
│  Impact: 3 modules affected | 1 constraint      │
│  Risk: Medium (shared API endpoint)              │
└─────────────────────────────────────────────────┘
```

**Interactions:**
- Type prompt → click "Expand" → see results
- Click "Copy" → expanded prompt copied to clipboard
- Click module name in expansion → highlights in dependency graph
- Hover constraint warning → see full constraint text

---

### Step 12: Skill App — Maintainer Mode UI

**What:** The interface for the maintainer to edit project config.

**Layout:**
```
┌─────────────────────────────────────────────────┐
│  [Project Selector ▼]         [Team | Maintainer]│
├──────────┬──────────────────────────────────────┤
│ Sidebar  │  Main Editor                          │
│          │                                       │
│ Modules  │  [Module: ResultsTab]                 │
│ ├ Config │  Name: Results Tab                    │
│ ├ Result │  Path: src/components/ResultsTab/     │
│ ├ Export │  Type: [frontend-component ▼]         │
│ ├ Monitor│  Description: [textarea]              │
│ └ Compare│  Depends on: [tag selector]           │
│          │  API Endpoints: [tag input]            │
│ Deps     │  State Keys: [tag input]              │
│          │                                       │
│ Constrnts│  [Save] [Delete]                      │
│          │                                       │
│ Changelog│                                       │
│          │  ─────────────────────────────        │
│ ────     │                                       │
│ [+ Add]  │  DEPENDENCY GRAPH                     │
│          │  [Interactive editor — drag to         │
│ [Scan]   │   connect modules]                    │
│          │                                       │
│ [Export] │                                       │
└──────────┴──────────────────────────────────────┘
```

**Interactions:**
- Click module in sidebar → edit in main panel
- Drag between nodes in graph → create dependency
- Click "+" → add new module
- Click "Scan" → generates bootstrap prompt to paste into Claude Code
- Click "Export" → downloads project.yaml and constraints.yaml

---

### Step 13: Governance Templates

**Files to create:**

**CODEOWNERS:**
```
# Prompt Expander config — maintained by designated owner only
/.prompt-expander/ @maintainer-github-username
/CLAUDE.md @maintainer-github-username
```

**OWNER:**
```
Prompt Expander Configuration
Maintained by: [Name]
Contact: [email]
Last reviewed: [date]

Changes to this directory require approval from the maintainer.
To propose a change, create a pull request and tag the maintainer.
```

**Setup Guide:**
- How to enable branch protection for `.prompt-expander/`
- How to add CODEOWNERS to the repository
- Team onboarding checklist (what new members need to know)

---

### Step 14: Integration Test

**Test on the Stress Test project:**

1. Run bootstrap scanner in Claude Code on `C:\Users\naras\Projects\12. Stress Test`
2. Review generated config files
3. Commit to Git
4. Open fresh Claude Code session in the project
5. Run test scenarios from Project Plan section 7
6. Load config in Skill App
7. Run same test scenarios through Tier 3 expansion
8. Compare results — both should produce equivalent scope

---

## 3. File Manifest

All files produced by this build:

```
deliverables/
├── 01_Architecture_Document.md        ← D1 (complete)
├── 02_Project_Plan.md                 ← D2 (complete)
├── 03_Build_Plan.md                   ← D3 (this document)
├── 04_Claude_Code_Instructions.md     ← D4 (next)
│
├── templates/
│   ├── CLAUDE.md                      ← D5
│   └── .prompt-expander/
│       ├── project.yaml               ← D6
│       ├── constraints.yaml           ← D6
│       └── changelog.md               ← D6
│
├── bootstrap/
│   └── scanner-prompt.md              ← D7
│
├── skill-app/
│   └── PromptExpander.jsx             ← D8
│
└── governance/
    ├── CODEOWNERS                     ← D9
    ├── OWNER                          ← D9
    └── setup-guide.md                 ← D9
```

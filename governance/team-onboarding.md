# Prompt Expander -- Team Onboarding Guide

## What is the Prompt Expander?

When working on a large project with Claude Code, short prompts like "fix the results tab" can cause problems. Claude Code may focus only on the mentioned file and miss connected modules -- for example, an export tab that shares the same API endpoint, or shared state that other pages depend on. These silent scope misses lead to bugs in parts of the code you didn't know were affected.

The Prompt Expander solves this by giving Claude Code a complete map of the project's modules, their dependencies, and the business rules that must be preserved. When you type a short prompt, the system automatically expands it to include connected modules, flags applicable constraints, and presents the full scope before Claude starts coding.

## First Time Setup (one command)

After cloning or pulling the repo:

```
python scripts/setup_prompt_expander.py
```

This registers the expansion hooks, installs PyYAML if needed, and builds the data file. Then restart Claude Code (close and reopen the terminal).

**Requirements:** Python 3.8+, bash (comes with Git for Windows on Windows). No API keys needed.

## How It Works

### In-Terminal Expansion (primary workflow)

Every prompt you type is automatically analyzed before Claude Code processes it. If the prompt relates to a module, you'll see an expansion:

```
You type: fix the loading spinner on the scenarios page

Claude Code shows:
  EXPANDED SCOPE:
    Primary: scenarios-page
    Connected: scenario-api-service -> scenario-backend-module
    Also verify: forward-stress-page, zustand-store
    Constraint: cycle-scoped-queries (breaking)

  OPTIONS:
    [1] Use expanded prompt (recommended)
    [2] Use my original prompt as-is
    [3] Let me modify the expanded prompt
```

Type `1` to proceed with the expanded scope, `2` to ignore it, or `3` to edit the expansion.

**When no modules are detected** (e.g., "please go ahead"), Claude Code uses conversation context to determine if the prompt relates to modules being discussed. If not, it processes normally.

**What gets skipped:** Single digits, confirmations (yes/no), shell commands (git/npm), and slash commands are never expanded.

### Tier 2 -- Structured (for explicit scope control)

For changes that span multiple modules, use the `CHANGE / SCOPE / VERIFY` format:

```
CHANGE: Add export functionality to the ECL results view
SCOPE: ecl-page -> ecl-api-service -> ecl-engine-backend-module
VERIFY: data-management-page, governance-page (both read activeCycleId)
```

The expansion hook enriches this with constraints and additional connected modules you might have missed.

**Example 2 -- Bug fix with known side effects:**
```
CHANGE: Fix the cycle stage not updating after sign-off approval
SCOPE: governance-service -> cycle-model -> governance-page
VERIFY: ecl-page (reads stage from store), scenarios-page (gated by stage)
CONSTRAINT: cycle-stage-gating -- actions must be gated by current stage
```

### Tier 3 -- Visual (Skill App in browser)

Open `skill-app/index.html` in any browser for a visual view:
- Module browser with search
- Constraint list with severity indicators
- Local expansion engine (same algorithm as the terminal hook)
- Copy-to-clipboard for expanded prompts

The Skill App auto-loads project data if the sync script has run. No paste needed.

## Daily Workflow

- **Simple changes:** Just type normally. The hook handles expansion.
- **Multi-module changes:** Use `CHANGE / SCOPE / VERIFY` for explicit scope.
- **Visual exploration:** Open `skill-app/index.html` to browse modules and constraints.
- **Always pull latest** before starting work -- config files may have been updated.

## What NOT to Do

- **Do not edit `.prompt-expander/` files directly.** These are maintained by the designated maintainer. If you find an issue, open a pull request.
- **Do not edit `CLAUDE.md` directly** unless you are the maintainer. The prompt interpretation rules and Response Protocol are carefully calibrated.
- **Do not delete or gitignore `.prompt-expander/`**. These files must be in version control for the team to share context.
- **Do not disable the hooks** in your settings.local.json. If expansion is too noisy, type `2` to skip it per-prompt.

## Reporting Issues

If the Prompt Expander gives incorrect results, report it so the config can be fixed:

1. **Missing dependency:** "When I changed module X, module Y broke, but the config doesn't show a connection between them."
2. **Incorrect expansion:** "The expander said module X would be affected, but it wasn't."
3. **Missing constraint:** "There's a business rule that should prevent this change, but no constraint flagged it."
4. **False positive keyword match:** "I typed 'go ahead' and it matched a module called 'ead'."

To report: open a pull request that adds or corrects the relevant entry in `project.yaml` or `constraints.yaml`, and tag the maintainer for review.

## Files Reference

| File | Location | Purpose |
|------|----------|---------|
| `CLAUDE.md` | Project root | Dependency map + interpretation rules + Response Protocol |
| `.prompt-expander/project.yaml` | Project root | Full module registry + dependency graph |
| `.prompt-expander/constraints.yaml` | Project root | Business rules + architectural constraints |
| `.prompt-expander/changelog.md` | Project root | History of config changes |
| `scripts/expand_prompt.py` | Project root | In-terminal expansion engine |
| `scripts/sync_prompt_expander.py` | Project root | Auto-sync scanner (runs via hook) |
| `scripts/setup_prompt_expander.py` | Project root | One-time team setup |
| `skill-app/index.html` | Project root | Visual Skill App (Tier 3) |
| `skill-app/data.js` | Project root | Auto-generated config for Skill App |

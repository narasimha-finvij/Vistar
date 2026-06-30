# Branch Protection Setup Guide

This guide configures branch protection so that only the designated maintainer can approve changes to `.prompt-expander/` and `CLAUDE.md`.

---

## GitHub

### 1. Add the CODEOWNERS file

1. Copy the `CODEOWNERS` file to your repository at one of these locations (GitHub checks in this order):
   - `.github/CODEOWNERS`
   - `docs/CODEOWNERS`
   - `CODEOWNERS` (root)
2. Replace `@narasimha-smv` with the maintainer's GitHub username.
3. Commit and push to the default branch (main/master).

### 2. Enable branch protection

1. Go to **Settings > Branches** in your GitHub repository.
2. Click **Add branch protection rule**.
3. Set **Branch name pattern** to `main` (or your default branch).
4. Enable these settings:
   - **Require a pull request before merging** -- checked
   - **Require approvals** -- set to 1
   - **Require review from Code Owners** -- checked
   - **Dismiss stale pull request approvals when new commits are pushed** -- checked
5. Click **Create** / **Save changes**.

### 3. Verify

1. Create a test branch and modify any file in `.prompt-expander/`.
2. Open a pull request to main.
3. Confirm that the PR shows "Review required from code owners" and lists the maintainer.
4. Only the maintainer should be able to approve and merge.

---

## GitLab

### 1. Set up code ownership

1. Create a `CODEOWNERS` file at the root of the repository.
2. Use the same format as the GitHub CODEOWNERS file. GitLab supports the same syntax.
3. Commit and push to the default branch.

### 2. Enable protected branches

1. Go to **Settings > Repository > Protected branches**.
2. Select your default branch (main/master).
3. Set **Allowed to merge** to "Maintainers" only.
4. Set **Allowed to push** to "No one" (forces merge requests).
5. Enable **Code owner approval required**.

### 3. Set up approval rules

1. Go to **Settings > Merge requests > Approval rules**.
2. Add a rule named "Prompt Expander Config".
3. Set the approver to the maintainer.
4. Set file path pattern to `.prompt-expander/*` and `CLAUDE.md`.

---

## Bitbucket

### 1. Set up branch permissions

1. Go to **Repository settings > Branch permissions**.
2. Add a branch permission for the default branch:
   - **Branch pattern:** `main` (or your default)
   - **Write access:** Restrict to maintainer only
   - **Merge via pull request:** Required

### 2. Set up default reviewers

1. Go to **Repository settings > Default reviewers**.
2. Add the maintainer as a default reviewer.
3. Set the file pattern to `.prompt-expander/**` and `CLAUDE.md`.
4. Require 1 approval from the maintainer.

---

## Verification Checklist

After setup, confirm all of these:

- [ ] Direct pushes to `.prompt-expander/` on the default branch are blocked
- [ ] Pull requests modifying `.prompt-expander/` require maintainer approval
- [ ] Pull requests modifying `CLAUDE.md` require maintainer approval
- [ ] The maintainer is automatically added as a reviewer for these files
- [ ] Other files in the repository are NOT affected by these restrictions

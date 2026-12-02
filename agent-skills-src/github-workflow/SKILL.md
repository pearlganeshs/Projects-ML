---
name: github-workflow
description: Manage Git branches, conventional commits, issues, pull requests, and CI status checks safely via GitHub CLI or MCP.
---

# GitHub Workflow

## Objective
Standardize repository operations, commit hygiene, pull request creation, and CI verification.

## Execution Steps
1. **Check Repo State:** Run `git status` and `git branch` first to verify the working tree and ensure changes are not made directly on `main`/`master`.
2. **Create Feature Branch:** Create a descriptive branch (`feat/<slug>`, `fix/<slug>`, or `chore/<slug>`) if on the default branch.
3. **Pre-Commit Verification:** Run local unit tests and linters before staging changes.
4. **Conventional Commits:** Group logical changes into atomic commits using `type(scope): concise summary`.
5. **Open or Update PR:** Push the branch and use `gh pr create` (or GitHub MCP) with a structured description covering **Summary**, **Changes**, and **Testing Done**.
6. **Monitor CI:** Check PR status checks (`gh pr checks`) and report any failures.

## Guardrails
- Never force-push (`git push --force`) to shared branches or commit `.env` files, API keys, or secrets.
- Always ask for confirmation before merging a pull request or deleting remote branches.

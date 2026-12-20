# Personal pilot onboarding

Read the [project overview](../README.md) for ownership and scope. Use Git and a Markdown viewer. No installation, credentials for local checks, environment variables, application server or deployment are required.

## Rehearse a contribution

1. In the pilot checkout run `git status -sb`. For initial setup expect `setup/pilot-template`. For subsequent changes follow the [branch and review rules](../CONTRIBUTING.md).
2. Draft a task locally using the [issue form](../.github/ISSUE_TEMPLATE/work.md). For example, ask whether a newcomer can find the PR target from the README.
3. Follow the [branching strategy](BRANCHING_STRATEGY.md). Draft a response using the [PR template](../.github/PULL_REQUEST_TEMPLATE.md) and record the checks below. Keep the exercise local. No project board is required.

## Manual checks

- Follow the README links through root onboarding to this guide and confirm the PR target is `main` and self-approval is excluded.
- Run `git check-ignore -v .env ai/local/note ai/temp/output .codex/auth.json`. Expect all four paths. Run `git check-ignore .env.example AGENTS.md src/.gitkeep tests/.gitkeep`. Expect no output and exit status 1.
- Check that [Claude](../CLAUDE.md) imports [AGENTS.md](../AGENTS.md) and [Copilot](../.github/copilot-instructions.md) links to the same file. AI use is optional. Read the shared instructions before editing.
- Review `git diff --check` and `git status --short -uall`. Inspect new files separately because ordinary diffs omit untracked files.

## Help

If files appear missing, check the current branch and use `git check-ignore -v` with the affected path. Contact @EbrahimGith privately for access or security questions.

# Personal pilot branching strategy

Use a main-only workflow. The default branch and PR target are both `main`. Treat it as protected manually. GitHub enforcement has not been verified.

Reserve `setup/pilot-template` for initial setup only.

For testing after setup, you may branch from `main` in this personal pilot repository using an issue-specific name such as `docs/12-clarify-setup`. The PR and independent review requirements still apply.

For official Nowruz Club projects, everyone including maintainers must use an issue branch in a personal fork.

Before a merge, complete the [manual checks](ONBOARDING.md), pass any applicable CI, resolve discussions and obtain approval from an authorized human other than the author. Request fresh review after significant changes. No independent reviewer is assigned yet. Only @EbrahimGith may merge after those conditions are met and the [pilot restrictions](../CONTRIBUTING.md) are satisfied.

There are no releases, hotfix branches or deployments planned.

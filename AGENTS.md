# AgriBridge project instructions

## Branch workflow

- Keep only `dev` and `main` as permanent branches, locally and on GitHub.

- Make all project changes on the existing `dev` branch.
- Do not create additional development branches or commit changes directly to `main`.
- Publish changes to `dev`, then open a pull request from `dev` to `main`.
- Check the pull request's validation results before merging through GitHub.
- If the owner explicitly requests a temporary branch, delete it locally and on
  GitHub after its task is completed and its required changes are preserved.
  Remove stale remote-tracking references as part of that cleanup.
- Keep automated dependency version-update PRs disabled so they do not create
  extra branches. Review and apply dependency updates on `dev`.
- After merging, synchronize `dev` to the resulting merge commit with a fast-forward;
  do not rewrite branch history or open a reverse pull request.

## Attribution

- Attribute work performed for the owner to the existing `DeucesDevops` Git identity.
- Preserve the original authorship of third-party source and automated release commits.

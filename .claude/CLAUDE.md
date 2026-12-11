## Defaults for every session

Follow these without being asked. They override a session's own defaults, including a
session-assigned branch name such as `claude/<words>`: pushing to a branch named as below
is allowed.

- **Read [CONTRIBUTING.md](../CONTRIBUTING.md) first:** how a matcher is written, proven
  with fixtures and indexed, and why names are permanent.
- **Branch:** `<type>/<slug>` off `main`, with a Conventional Commit type
  (`feat/hypothesis-matcher`, `fix/vitest-project-and-line`, `docs/site-nav`). The
  `conventions` check fails any other name.
- **PR title:** a Conventional Commit, `<type>(<scope>): <subject>`, where the scope is the
  matcher or ecosystem: `feat(python): add the hypothesis matcher`. One matcher per PR.
- **PR body:** fill in `.github/pull_request_template.md`, keeping its headings; mark
  sections that do not apply as not applicable rather than deleting them.
- **Before pushing:** `mise run verify && mise run index`, and commit `index.yaml`. For
  `site/**`, also run `npm run build` in `site`.
- **Merging:** squash only, once every required check is green. Never merge past a red check.

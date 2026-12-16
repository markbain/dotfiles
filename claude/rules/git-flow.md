## Git flow

Follow git flow by default in every repo, without being asked. Assume it applies unless the
repo clearly does not use it (no `develop` branch, or a documented alternative in its own
CLAUDE.md).

- `main` is production-released code. Never commit to it directly.
- `develop` is the integration branch. Day-to-day work happens here or on a branch off it.
- Feature work: `git flow feature start {name}` (branches off `develop`).
- Releases: cut `release/x.y.z`, put the version-bump commit on it, merge to `main`, tag,
  then merge back into `develop`.
- Hotfixes: `hotfix/x.y.z` off `main`, merged to both `main` and `develop`.

Tags are `X.Y.Z` with **no `v` prefix**. Semantic versioning: fixes only = patch, new features
or changes = minor, breaking change or major redesign = major.

Before starting work, check the current branch. If it is `main`, branch first rather than
committing there. If a repo has git flow config but the branch layout has drifted, say so
rather than silently working around it.

Never push or merge without being asked - merge and push are the user's decisions, not
side effects of finishing a task.

**One standing exception: internal tooling may merge into `develop` without asking** (Mark,
16 December 2026, because his reviews were the bottleneck). All of these must hold:

- The repo is the studio's own tooling (`bain-studio`, `bain-skills`, `bain-tools`,
  `upwork-proposals`), or the theme factory: `bain-theme-factory` and the repos of the themes it
  makes. Never a client repo, a plugin, or bain.design.
- A separate session, not the one that wrote the code, has reviewed the branch and found nothing
  that must be fixed first.
- The test suite passes on the merged result.

Then merge with `--no-ff` and tick the task off with `sync.py --complete-task`. Work that needs
Mark's decision, or spends money, sends anything or touches a live site, still goes to him.
Releases, merges to `main` and pushes stay his. A factory theme is never uploaded without his
sign-off.

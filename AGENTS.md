# Agent instructions

Personal plugin marketplace for Claude Code and Codex: agents, commands, rules and skills shared by both hosts.

- **Read first:** [README.md](README.md) and [docs/codex.md](docs/codex.md) (layout, shared skills, maintenance and
  verification).
- **Public repository:** never put a secret, a private hostname or a private repository name in any file.
- **Changing a plugin** needs a version bump: `scripts/bump_version.py <plugin> [patch|minor|major]` (CI fails without
  one). A new skill is also added to the plugin's README and to the frozen catalog in `tests/test_codex_manifests.py`.
- **Tests:** `python3 -I -m unittest discover -s tests`; hook tests `plugins/*/hooks/test-*.sh`;
  `python3 -I scripts/check_version_bump.py origin/main` after committing.
- **Where a branch's state lives:** work that may outlive the session keeps its state in `docs/plans/<slug>/`, where
  `plan.md` names the branch, with `tasks.md` and a `handoff.md` beside it. Keep them current, commit and
  push the branch at each milestone (skill `development-lifecycle:work-state`). A change finished in one session needs
  no state file.

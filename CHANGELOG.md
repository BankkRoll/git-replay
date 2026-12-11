# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.3]

### Fixed

- The bisect stage now recognises the quoted `'bad'` term that newer git prints
  when it finds the first bad commit, so bisect runs complete again.

### Security

- Raised minimum versions of @anthropic-ai/sdk (0.112.5), @openai/codex-sdk
  (0.145.0) and zod (4.6.7), and refreshed transitive dependencies to clear all
  open Dependabot advisories.

### Changed

- CI now tests only the Node versions declared in `engines` (20 and 22).

## [0.1.2]

### Changed

- Upgraded dependencies: zod 3→4, TypeScript 5→6, ESLint 9→10, vitest 2→4 (with vite 6), @types/node 22→25.
- Bumped CI actions: checkout, setup-node, and pnpm/action-setup to v6 (addresses the Node 20 runner deprecation).

## [0.1.1]

### Fixed

- `bin` path so npm installs the `replay` command correctly.

### Changed

- Published as `git-replay` (the `replay` name was taken); the installed command is still `replay`.

## [0.1.0]

### Added

- Initial release: `init`, `run`, and per-stage commands (`reconstruct`, `bisect`, `localize`, `fix`).
- Deterministic pipeline: reconstruct → bisect → localize → fix, with red→green test and green-suite gates.
- Credential resolution: explicit provider keys → Vercel AI Gateway key/OIDC → local Claude/Codex subscription.
- Subscription backend drives the Claude Agent SDK / Codex SDK so the agent owns its own session.
- Resumable checkpoints keyed on bug + repo HEAD; isolated git worktrees for every stage.

[Unreleased]: https://github.com/BankkRoll/git-replay/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/BankkRoll/git-replay/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/BankkRoll/git-replay/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/BankkRoll/git-replay/releases/tag/v0.1.0

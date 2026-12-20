# Changelog

All notable changes to Idea Gatekeeper are documented in this file.

## [Unreleased]

- Added a no-install prompt, a one-glance example table, inline evidence-level definitions, and `templates/prompts.md` to all six READMEs.
- Accept user-provided evidence materials (notes, exports, links, or files) in any mode, state the assumed mode in non-interactive runs, and require the complete artifact on an early exit.
- `business` mode now asks whether an existing product already solves the problem; added a matching red flag and clarified the `REJECTED` rule for existing solutions.
- Added Portuguese, French, Japanese, and Simplified Chinese README translations (`README.pt.md`, `README.fr.md`, `README.ja.md`, `README.zh.md`) and a six-language switch row in all READMEs.
- Improved SVG accessibility in `readme/assets/hero.svg` and `readme/assets/workflow.svg`: `<title>`/`<desc>` labels, system font stacks, and AA text contrast.
- Added `examples/003-hackathon/` (offline-first QR menu for food trucks, 10-minute fast pass, `PIVOT` on assumptions) and linked it from the hackathon sections of `README.md` and `README.es.md`.
- Added `version: 0.1.0` to `SKILL.md` frontmatter and documented OpenCode skill discovery and manual installation in `CONTRIBUTING.md` (no central registry or `opencode skill install` command exists as of OpenCode 1.19.5).
- Repository topics, dedicated 1280×640 social preview source (`readme/assets/social-preview.svg`), and a dynamic release badge in `README.md` and `README.es.md`.
- Hackathon fast-pass recipe and verified `git clone` command in `README.md` and `README.es.md`.

## [0.1.0] - 2026-12-18

### Added

- Initial release: pure-Markdown pre-flight idea evaluation skill with `business` and `repo` modes, a hackathon fast pass, adversarial CRITIC questions, a pragmatic MVP cut, and a YAML scorecard.
- Mandatory frontmatter contract: `phase: -1-idea-eval`, `mode`, `status`, `viability_score`, `overengineering_risk`, `mvp_ready`, `evidence_level`.
- Separation of potential (`viability_score`) from confidence (`evidence_level`); `APPROVED` requires `mvp_ready: true` and `partial` or `validated` evidence.
- Fast-exit rule in `CRITIC.md`: stop asking once the kill assumption is confirmed.
- `AGENTS.md` output contract for downstream agents (documentation only; no automatic gate).
- Optional input template and two illustrative examples: `001-business` (`PIVOT`, assumptions) and `002-repo` (`APPROVED`, partial evidence).
- Markdownlint configuration and CI workflow.

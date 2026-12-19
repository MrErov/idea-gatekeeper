# Contributing to Idea Gatekeeper

Idea Gatekeeper is a methodology skill, not a codebase. Changes are judged by clarity, token discipline, and harness agnosticism.

## Rules

1. **Pure Markdown.** No runtime, dependencies, SDKs, or harness-specific code in the skill files.
2. **Numbered protocol, concrete anti-patterns.** Protocol steps are numbered; anti-patterns name the forbidden behavior, not a vague principle.
3. **Standard YAML.** Frontmatter must be ordinary YAML; quote string values that contain `": "`.
4. **Stable contract.** The verdict comes from the YAML frontmatter in `SCORECARD.md`. Adding or renaming a field requires updating `AGENTS.md`, both examples, and `CHANGELOG.md`.
5. **Small by design.** Keep questions, templates, and output concise. No full questionnaires, no multi-page market research, no extra artifacts.
6. **Update the evidence.** When behavior changes, update at least one example and the `CHANGELOG.md` entry.
7. **Lint before opening a PR.** Run markdownlint with `.markdownlint.json`; the CI workflow runs the same check.

## Proposing a Change

Open an issue first with:

- the concrete pain point or ambiguity (with an example);
- the minimal change you propose;
- the effect on the output contract, token cost, and existing examples.

Small clarifications and typo fixes can go straight to a PR.

## OpenCode installation and discovery

OpenCode has no central skill registry or `opencode skill install` command as of version 1.19.5. It discovers skills from local folders and, optionally, HTTP catalogs configured in `opencode.json`/`opencode.jsonc`; see the [OpenCode skills documentation](https://opencode.ai/docs/skills/).

- **Global install:** copy this repository folder to `~/.config/opencode/skills/idea-gatekeeper`.
- **Project install:** copy it to `.opencode/skills/idea-gatekeeper` inside the target project.
- **Verify discovery:** run `opencode debug skill` and confirm `idea-gatekeeper` is listed.
- **Compatibility paths:** OpenCode also scans `~/.claude/skills` and `~/.agents/skills`.
- **HTTP catalog:** host an `index.json` with a `skills` entry for `idea-gatekeeper` and point the `skills` configuration at its base URL; increment the catalog entry `version` when the files change. `SKILL.md` carries `version: 0.1.0` for portability.

Keep the folder name and the `name` frontmatter aligned (`idea-gatekeeper`); the ID is derived from the path.

## License

By contributing, you agree that your contributions are licensed under the MIT License.

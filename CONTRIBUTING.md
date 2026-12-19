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

## License

By contributing, you agree that your contributions are licensed under the MIT License.

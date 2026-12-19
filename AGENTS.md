# AGENTS.md — Contract for AI Agents

This repository is a pure-Markdown skill. It has no runtime, no tests, and no build step.

## If You Are Evaluating an Idea

1. Read `SKILL.md`, then `CRITIC.md`, `ARCHITECT.md`, and `SCORECARD.md` in that order.
2. Follow the protocol in `SKILL.md`. Do not skip CRITIC or the mandatory "What will NOT be built" section.
3. Inspect the target repository read-only in `repo` mode. Never modify the target project.
4. Work only within the limits in `SKILL.md`: no code, no specs, no commits, no invented evidence.
5. Output the artifact per `SCORECARD.md`. Only write it to a path when the user provides one or approves saving.

## Output Contract (Consumers)

Recommended path: `specs/idea-eval.md` in the target project. The artifact begins with:

```yaml
---
phase: -1-idea-eval
mode: business | repo
status: APPROVED | PIVOT | REJECTED
viability_score: 1-10
overengineering_risk: LOW | MEDIUM | HIGH
mvp_ready: true | false
evidence_level: assumptions | partial | validated
---
```

A downstream agent or workflow that chooses to consume this artifact MUST:

1. Read **only** the YAML frontmatter for the verdict; never infer a verdict from prose.
2. Treat a missing file as "no evaluation" (do not block).
3. Treat missing, malformed, or invalid frontmatter as "not approved".
4. On `PIVOT` or `REJECTED`: do not start Phase 0 (Context) or Phase 1a (Spec); report the status and ask the Navigator to re-evaluate with Idea Gatekeeper or provide new evidence.
5. On `APPROVED`: proceed to Phase 0 or 1a only if `mvp_ready: true` and `evidence_level` is `partial` or `validated`; otherwise treat it as not approved.
6. Never edit the artifact to change its verdict; the Navigator owns the decision.

This contract is documentation only. Neither this repository nor Poseidon Agent enforces it today.

## If You Are Modifying This Repository

- Keep it pure Markdown and harness-agnostic.
- Use standard YAML in frontmatter; quote string values that contain `": "`.
- Keep protocol steps numbered and anti-patterns concrete.
- Update `CHANGELOG.md` and the examples when the output contract or questions change.
- Run markdownlint before finishing.

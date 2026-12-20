# SCORECARD — Contract and Verdict

The verdict comes only from the YAML frontmatter. Prose explains it; it never overrides it.

## Mandatory Frontmatter

The artifact MUST start with this YAML block, with exactly these keys:

```yaml
---
phase: -1-idea-eval
mode: business
status: APPROVED
viability_score: 7
overengineering_risk: LOW
mvp_ready: true
evidence_level: partial
---
```

### Allowed values

| Key | Values | Meaning |
| ----- | -------- | --------- |
| `phase` | `-1-idea-eval` | Fixed marker for this contract. |
| `mode` | `business`, `repo` | Lens used for the evaluation. |
| `status` | `APPROVED`, `PIVOT`, `REJECTED` | Verdict; uppercase. |
| `viability_score` | integer `1`–`10` | Potential if the assumptions hold. Not confidence. |
| `overengineering_risk` | `LOW`, `MEDIUM`, `HIGH` | Complexity risk of the proposed approach. |
| `mvp_ready` | `true`, `false` | A concrete MVP cut, non-goals, and exit criteria exist. |
| `evidence_level` | `assumptions`, `partial`, `validated` | Confidence in the evidence. |

### evidence_level

- `assumptions`: the evaluation is based only on the idea text or belief; no external evidence.
- `partial`: some real signal (personal experience, repo files or issues, a few users, observed spend), but key gaps remain.
- `validated`: real-world evidence outside opinion (interviews, measured usage, repository metrics, payment or commitment).

## Ranges and Guidance

- `viability_score`: 1–3 weak or no reason to exist; 4–5 uncertain; 6–7 promising with open gaps; 8–10 strong evidence and a clear path.
- `overengineering_risk`: `LOW` = simple, reversible, uses existing capabilities; `MEDIUM` = some new moving parts or scope; `HIGH` = new subsystem, infrastructure, or speculative scale. `HIGH` is informative: when present, cut scope in ARCHITECT before proceeding.
- `mvp_ready` is `true` only when ARCHITECT produced the MVP, the "What will NOT be built" list, and exit criteria.

## Verdict Rules

- **APPROVED** — the problem and user are credible; the kill assumption is not confirmed; the MVP is concrete; no simpler existing solution covers it. Requires `mvp_ready: true` and `evidence_level` of `partial` or `validated`.
- **PIVOT** — the problem may be real, but the approach, user, scope, or evidence is insufficient. The immediate next step is the smallest experiment in ARCHITECT; re-run after it. This is the maximum verdict when `evidence_level: assumptions`.
- **REJECTED** — the kill assumption is confirmed, there is no compelling problem, or a simpler alternative or an existing product already solves it for the target users. Do not build; reopen only with new evidence.

### Consistency Rules

1. `evidence_level: assumptions` → `status` must be `PIVOT` or `REJECTED`; never `APPROVED`.
2. `status: APPROVED` → `mvp_ready` must be `true` and `evidence_level` must be `partial` or `validated`.
3. `status: REJECTED` → `mvp_ready` is normally `false`; set it to `false` unless a concrete MVP cut is still worth recording.
4. A high `viability_score` never overrides low evidence or `mvp_ready: false`.
5. `overengineering_risk` is informative, not an automatic veto; if it is `HIGH`, the ARCHITECT non-goals must show the scope cut.
6. An early exit (the kill assumption is confirmed in question 1 or 2) still emits the complete artifact with `PIVOT` or `REJECTED`; unanswered questions are recorded as open risks.

## Artifact Body Template

```markdown
# Idea Evaluation: <name>

## Idea
<one paragraph>

## Evidence
<list of observed facts with source; mark assumptions explicitly>

## CRITIC
### Kill assumption
...

### Questions and evidence
...

### Open risks
...

## MVP (minimum)
...

## Smallest experiment
...

## What will NOT be built
...

## Verdict
<status>: <two-sentence reason>

## Next step
<the single next action; if not APPROVED, the experiment or evidence needed to re-run>
```

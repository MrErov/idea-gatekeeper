---
phase: -1-idea-eval
mode: repo
status: APPROVED
viability_score: 8
overengineering_risk: LOW
mvp_ready: true
evidence_level: partial
---

# Idea Evaluation: JSON output for lintext

## Idea

Add a `--format json` flag to `lintext` so CI and scripts consume structured findings instead of scraping colored stdout.

## Evidence

- `.github/workflows/ci.yml` matches stdout with a regex that already broke when the summary wording changed.
- Issue #42 (6 comments) requests machine-readable output; `scripts/check_docs.py` duplicates the regex.
- `src/lintext/report.py` already has a list of `Finding` dataclasses before text formatting, so the change reuses existing data.
- No measured count of downstream users; adoption beyond the known consumers is assumed, hence `partial` rather than `validated`.

## CRITIC

### Kill assumption

If exit codes and `--quiet` already cover CI's need without parsing stdout, structured output adds no value.

### Questions and evidence

| # | Question | Answer | Evidence type |
| --- | ---------- | -------- | --------------- |
| 1 | What observed pain exists in the repo? | CI regex broke on a summary wording change; issue #42 requests JSON; regex duplicated in `scripts/check_docs.py`. | observed |
| 2 | Does the repo, stdlib, or a dependency already solve it? | No machine-readable format; `--quiet` only suppresses output; no existing serializer. | observed |
| 3 | What is the simplest alternative? | Keep regex scraping, or emit one JSON line per finding; scraping is the current bug, and line-delimited JSON would lose summary counts. A single `--format json` reuses the existing formatter. | reported / assumed |
| 4 | What gets harder if this exists? | The JSON schema becomes a compatibility contract; it must be versioned and covered by snapshot tests. No new dependency or subsystem. | assumed |

### Open risks

- JSON schema compatibility for future versions — severity: medium
- Number of downstream consumers outside this repo unknown — severity: low

## MVP (minimum)

- Add `--format json` to the CLI; the default remains human-readable text.
- Serialize the existing `Finding` list as `{"version": 1, "findings": [...]}` using the standard library `json` module.
- Add snapshot tests for success, warnings, errors, and empty results; update CI and `scripts/check_docs.py` to consume the JSON flag.

## Smallest experiment

Open a draft PR with the flag, schema, and snapshot tests; ask the CI owner to run the workflow against the draft branch before merging. Pass signal: CI and `scripts/check_docs.py` drop both regexes and pass on the draft.

## Stack and dependencies

- Existing Python 3.10+ standard library (`json`, `argparse`). No new dependencies.
- Reuse `Finding` dataclasses and the existing reporter entry point.

## What will NOT be built

- No HTML, JUnit, SARIF, or IDE-specific reporters.
- No configurable schema, plugin system, or output templating.
- No remote upload, dashboard, or GitHub annotation integration.
- No changes to human-readable output or existing flags.

## Exit criteria

Draft PR passes the existing suite plus new snapshot tests; CI and `scripts/check_docs.py` parse JSON without regex; no regression in default output.

## Verdict

APPROVED: the pain is observed in the repo, a simpler alternative does not exist, and the MVP reuses existing structures with low complexity. Evidence is partial because downstream adoption beyond the known scripts is assumed.

## Next step

Implement the MVP as a draft PR and verify it with the CI owner before merging.

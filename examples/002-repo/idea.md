# Idea: JSON output for lintext

> Illustrative example for the Idea Gatekeeper dry-run. The repository, issue numbers, and outputs are fictional.

## Mode

repo

## Problem

CI jobs scrape the colored stdout of the `lintext` CLI with regex to detect lint findings or count them. A recent pipeline broke when the summary line changed from "3 issues" to "3 problems".

## User / Context

`lintext` is a small Python CLI that prints Markdown lint findings as colored text. It is maintained by a two-person team, uses pytest, builds its CLI with argparse, and has no runtime dependencies beyond the standard library.

## Current alternative

- `.github/workflows/ci.yml` parses stdout with a regex such as `(\d+) (?:issues|problems)`.
- `scripts/check_docs.py` duplicates the same regex.
- `grep -q` detects failures but loses counts and locations; no JSON payload exists.
- The CLI has a `--quiet` flag that changes output volume, not format.

## Proposed solution

Add a `--format json` flag that emits a versioned JSON payload of findings while keeping the current human-readable output as the default.

## Evidence

- `.github/workflows/ci.yml` parses stdout with a regex that already broke when the summary wording changed.
- Issue #42 (open, 6 comments) asks for machine-readable output.
- `scripts/check_docs.py` duplicates the same regex.
- `src/lintext/report.py` already builds a list of `Finding` dataclasses before formatting them as text.

## Constraints / Costs

- No new dependencies; Python 3.10+ standard library only.
- Existing CLI flags and human-readable output must not change.
- Two-person team; keep the change small and reviewable.

## MVP hypothesis

A `--format json` flag reusing the existing `Finding` list and a stable schema (`version`, `findings`), covered by snapshot tests.

## What would make you kill this idea?

If the existing `--quiet` and exit-code contract already solves CI's need, or if JSON output would require rewriting the reporting layer.

# Idea Gatekeeper

**Decide whether an idea deserves to be built — before spending tokens or code.**

<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/README-English-287e84?style=for-the-badge" alt="English" height="28"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/README-Espa%C3%B1ol-287e84?style=for-the-badge" alt="Español" height="28"></a>
  <a href="./README.pt.md"><img src="https://img.shields.io/badge/README-Portugu%C3%AAs-287e84?style=for-the-badge" alt="Português" height="28"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/README-Fran%C3%A7ais-287e84?style=for-the-badge" alt="Français" height="28"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/README-%E6%97%A5%E6%9C%AC%E8%AA%9E-287e84?style=for-the-badge" alt="日本語" height="28"></a>
  <a href="./README.zh.md"><img src="https://img.shields.io/badge/README-%E4%B8%AD%E6%96%87-287e84?style=for-the-badge" alt="中文" height="28"></a>
</p>

<p>
  <a href="https://github.com/MrErov/idea-gatekeeper/releases"><img src="https://img.shields.io/github/v/release/MrErov/idea-gatekeeper?style=for-the-badge" alt="Latest release" height="28"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-397b53?style=for-the-badge" alt="License: MIT" height="28"></a>
</p>

<p>
  <img src="readme/assets/hero.svg" width="100%" alt="Idea Gatekeeper: pre-flight idea evaluation in pure Markdown. CRITIC, ARCHITECT and SCORECARD produce a YAML verdict; real example output: PIVOT. Alpha 0.1.0, MIT.">
</p>

Idea Gatekeeper is a harness-agnostic, pure-Markdown pre-flight skill. It evaluates a business idea, hackathon project, new repository, or feature proposal with an adversarial critic, an MVP cut with explicit non-goals, and a structured YAML verdict.

**Status: alpha `0.1.0`.** A small personal skill, not a hosted service or automatic gate. The output contract is documented in [`AGENTS.md`](AGENTS.md); nothing enforces it today.

**You bring:** an idea and what you actually know about it — notes, files, or `unknown`. **You get:** a Markdown artifact with a YAML verdict, the questions and evidence behind it, a minimum MVP, explicit non-goals, and the next step.

## Why this instead of just asking an LLM?

- **Three gates, not one prompt.** [CRITIC](CRITIC.md) names the kill assumption — the assumption that, if false, removes the idea's reason to exist — and stops early when it is confirmed. [ARCHITECT](ARCHITECT.md) cuts to a reversible MVP; [SCORECARD](SCORECARD.md) writes the verdict.
- **Score is not confidence.** `viability_score` rates potential if the assumptions hold; `evidence_level` records what was actually observed. `evidence_level: assumptions` can never produce `APPROVED`.
- **Two modes plus a fast pass.** `business` for products and services, `repo` for features and repositories (reads the target repo read-only before asking), and a 3-question fast pass for hackathons or hard deadlines.
- **No runtime.** Four Markdown files and optional examples; no package, database, SDK, or dashboard.
- **Agent-readable verdict.** YAML frontmatter lets a downstream step consume the verdict without parsing prose — if it opts in.

It is **not** market research (no web browsing or TAM/SAM/SOM), **not** a spec or code review, and **not** a guarantee that an idea will work.

## Quick start

Idea Gatekeeper is plain Markdown: no runtime, package, or build step.

**Fastest path (no install):** in any agent that can read URLs, paste this prompt and replace the last line:

```text
Read these four files before answering:
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SKILL.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/CRITIC.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/ARCHITECT.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SCORECARD.md

Then apply Idea Gatekeeper to this idea: <your idea>
```

If your agent cannot read URLs, clone the repository or paste the four files into context. Ready-made prompts for each mode are in [`templates/prompts.md`](templates/prompts.md).

To install it as an OpenCode skill, clone the repository (or download it), then from the folder that contains it:

```bash
git clone https://github.com/MrErov/idea-gatekeeper.git
mkdir -p ~/.config/opencode/skills
cp -r idea-gatekeeper ~/.config/opencode/skills/idea-gatekeeper
```

These commands assume a POSIX shell (macOS, Linux, or WSL); on Windows, copy the folder to `%USERPROFILE%\.config\opencode\skills\idea-gatekeeper` instead.

For any other harness or chat model, add [`SKILL.md`](SKILL.md), [`CRITIC.md`](CRITIC.md), [`ARCHITECT.md`](ARCHITECT.md), and [`SCORECARD.md`](SCORECARD.md) to context and ask it to evaluate your idea. [`templates/idea.template.md`](templates/idea.template.md) is an optional input template.

Then send the idea:

```text
Use Idea Gatekeeper on this business idea:
<describe the idea, user, current alternative, evidence, and constraints>
```

For a repository feature, use `repo` mode: `Evaluate this feature proposal for this repository with Idea Gatekeeper (repo mode): ...`. For a hackathon or hard deadline, use the fast pass below: 3 questions, a one-demo MVP, and non-goals. Mode is inferred from the request; if it is ambiguous, the skill asks once.

The skill returns the artifact in chat and offers to save it. To write it directly, add: *"Write the artifact to `specs/idea-eval.md`."*

## Hackathon fast pass

Use the fast pass when the team has minutes, not days, to choose what to build. It asks up to 3 critical questions, cuts to a one-demo MVP, and requires a **What will NOT be built** list.

1. **Start with the deadline.** Send: `Fast pass: we have 10 minutes at a hackathon. Should we build <idea>?` The skill states the time box and the kill assumption, then asks one question at a time (at most 3) and stops early if the kill assumption is confirmed.
2. **Answer with what you know.** Name the specific people with the problem and what they use today. Vague answers count as assumptions, not evidence; if that is all you have, the verdict is capped at `PIVOT` or `REJECTED`.
3. **Read the verdict.** `REJECTED` means change the idea now; `PIVOT` means run the smallest experiment or narrow the demo first; `APPROVED` requires a concrete MVP and `partial` or `validated` evidence.
4. **If you proceed, build only the MVP.** Respect the one-demo MVP, the exit criteria, and the **What will NOT be built** list. Ask to save the artifact to `specs/idea-eval.md` if the team wants a record.

Worked example: [`examples/003-hackathon/`](examples/003-hackathon/idea.md) runs the fast pass on an offline-first QR menu for food trucks (fictional) and stops after question 2 with `PIVOT`.

This is a scoping and go/no-go recommendation, not market research or a guarantee that the demo will work or win.

## See it work

| Example | Mode | Verdict | Evidence | What it shows |
| --- | --- | --- | --- | --- |
| [`001-business`](examples/001-business/idea.md) | `business` | `PIVOT` | `assumptions` | Assumptions-only evidence caps the verdict at `PIVOT` |
| [`002-repo`](examples/002-repo/idea.md) | `repo` | `APPROVED` | `partial` | Read-only repository inspection and reuse of existing code |
| [`003-hackathon`](examples/003-hackathon/idea.md) | `business`, fast pass | `PIVOT` | `assumptions` | Early exit at question 2 when the kill assumption is confirmed |

[`examples/001-business/`](examples/001-business/idea.md) is a complete dry run for a fictional business idea, LatePay (names and numbers are illustrative). Its evaluation starts with:

```yaml
---
phase: -1-idea-eval
mode: business
status: PIVOT
viability_score: 6
overengineering_risk: MEDIUM
mvp_ready: true
evidence_level: assumptions
---
```

The evidence is only assumptions, so the verdict rules cap the result at `PIVOT`; the next step is the smallest experiment before writing code. The full output is in [`examples/001-business/idea-eval.md`](examples/001-business/idea-eval.md). [`examples/002-repo/`](examples/002-repo/idea.md) shows `repo` mode: a feature grounded in files and an issue, evaluated as `APPROVED` with `evidence_level: partial`.

## How it works

<p>
  <img src="readme/assets/workflow.svg" width="100%" alt="Workflow: CRITIC (kill assumption), ARCHITECT (MVP and non-goals), SCORECARD (YAML verdict), and the artifact specs/idea-eval.md. If CRITIC confirms the kill assumption, it stops early with REJECTED or PIVOT.">
</p>

The main path is **CRITIC → ARCHITECT → SCORECARD → artifact**. CRITIC states the kill assumption and asks one question at a time, at most 5 (3 in fast pass); if the kill assumption is confirmed in question 1 or 2, it stops early and proposes `REJECTED` or `PIVOT`. An early exit still emits the complete artifact, with unanswered questions as open risks. ARCHITECT then defines the minimum MVP, the smallest experiment, the stack with the fewest new moving parts, and the mandatory **What will NOT be built** list. SCORECARD writes the artifact with YAML frontmatter; the verdict comes from the frontmatter only, and prose explains it.

## Verdicts and evidence

| `status` | Meaning | Typical next step |
| --- | --- | --- |
| `APPROVED` | Credible problem, concrete MVP, no simpler alternative; requires `mvp_ready: true` and `partial` or `validated` evidence | Proceed to context and spec if the human owner decides to |
| `PIVOT` | Problem may be real, but the approach, scope, or evidence is insufficient; the maximum verdict when evidence is only assumptions | Run the smallest experiment, then re-evaluate |
| `REJECTED` | Kill assumption confirmed, no compelling problem, or a simpler alternative already covers it | Do not build; reopen only with new evidence |

`viability_score` (1–10) measures potential if the assumptions hold, not confidence; `evidence_level` records the real-world evidence behind the evaluation. Full rules are in [`SCORECARD.md`](SCORECARD.md).

- `assumptions`: only the idea text or belief; no external evidence.
- `partial`: some real signal (personal experience, repo files or issues, a few users, observed spend), with key gaps remaining.
- `validated`: real-world evidence outside opinion (interviews, measured usage, repository metrics, payment or commitment).

## Artifact contract

Every artifact starts with exactly these YAML keys: `phase` (`-1-idea-eval`), `mode` (`business` | `repo`), `status` (`APPROVED` | `PIVOT` | `REJECTED`), `viability_score` (integer 1–10), `overengineering_risk` (`LOW` | `MEDIUM` | `HIGH`), `mvp_ready` (`true` | `false`), and `evidence_level` (`assumptions` | `partial` | `validated`). The recommended path is `specs/idea-eval.md`.

Consistency rules: `evidence_level: assumptions` can only yield `PIVOT` or `REJECTED`; `APPROVED` requires `mvp_ready: true` and `partial` or `validated` evidence; a high `viability_score` never overrides low evidence.

[`AGENTS.md`](AGENTS.md) defines a documentation-only contract for downstream agents: read only the frontmatter for the verdict, treat a missing file as "no evaluation", treat malformed frontmatter as not approved, and never edit the verdict. Nothing in this repository enforces that contract.

## Limits

- **Not market research.** It does not browse the web, estimate market size, or verify competitors by default.
- **Evidence is self-declared.** `evidence_level` records what the skill or user could show; it is not cryptographic proof.
- **The verdict is a recommendation.** The human owner (called the Navigator in the skill files) owns the decision and can override it with new evidence.
- **No automatic gate.** Downstream agents must opt in; nothing enforces `APPROVED`, `PIVOT`, or `REJECTED` here.
- **Examples are illustrative.** Names, repositories, issues, and numbers in the examples are fictional.
- **Alpha.** Version `0.1.0` is the first release; expect small refinements.

## Prior art

| Project | Focus | How Idea Gatekeeper differs |
| --- | --- | --- |
| [`idea-validator-claude-skill`](https://github.com/ananyam11/idea-validator-claude-skill) | Claude skill that generates a 7-tab business idea analysis artifact | Adds `repo` mode and a short Markdown artifact with a YAML verdict instead of a multi-tab artifact |
| [`jtbd-idea-validator-agent`](https://github.com/jmanhype/jtbd-idea-validator-agent) / [`AI-Startup-Idea-Validator`](https://github.com/Nikki03-tech/Ai-startup-idea-validator) | Validation agents with a Python runtime (for example, a Jobs-to-be-Done pipeline or multi-agent research and MVP recommendations) | Pure Markdown; no runtime, dependencies, or infrastructure |
| [`idea-scout`](https://github.com/Mathews-Tom/idea-scout) | Validation pipeline with parallel market research, competitive analysis, and a scored GO/CAUTION/NO-GO report | One lightweight skill, 3–5 targeted questions, no automated research |
| Spec-driven development tooling, e.g. [`mcp-server-spec-driven-development`](https://github.com/formulahendry/mcp-server-spec-driven-development) and [Keel Nav](https://github.com/MrErov/keel-nav) | Structures the spec and implementation flow before coding | Runs before Phase 0 or a spec exists: decides whether the idea deserves a spec at all; complementary, not a replacement |

If you need market sizing or multi-agent research, use a research tool. Idea Gatekeeper is for the fast go / pivot / no-go decision.

## Relationship to Keel Nav and Poseidon Agent

Idea Gatekeeper is an optional pre-flight companion, not a phase of [Keel Nav](https://github.com/MrErov/keel-nav)'s 5-phase flow, and it does not modify Keel Nav or [Poseidon Agent](https://github.com/MrErov/poseidon-agent).

- Keel Nav's Goldfish Audit (Phase 1) reviews a **spec** against the repository; Idea Gatekeeper reviews an **idea** before any spec exists.
- Poseidon Agent does not read `specs/idea-eval.md` today. The [`AGENTS.md`](AGENTS.md) contract is available for any agent or workflow that chooses to consume it later.

## Status and contributing

Alpha `0.1.0`. Changes are listed in [`CHANGELOG.md`](CHANGELOG.md); contribution rules are in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

MIT. See [`LICENSE`](LICENSE).

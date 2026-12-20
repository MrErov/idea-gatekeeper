---
name: idea-gatekeeper
version: 0.1.0
description: Pre-flight validation for business ideas, hackathon projects, new repositories, and new features before spending tokens or code. Use when the user wants to decide whether an idea deserves to be built, needs critical questions, an MVP cut, or a structured APPROVED / PIVOT / REJECTED verdict.
---

# Idea Gatekeeper

A pre-flight gate for ideas. Evaluate the idea, not the implementation.

**Scope:** decide whether an idea deserves to be built and what the smallest test is. It does **not** write code, specs, tests, or commits. It does **not** replace Keel Nav's Goldfish Audit (Phase 1), which reviews a spec against the repository.

## When to Use

- The user has a business idea and wants to test it before investing time or money.
- The user is in a hackathon and needs to cut scope before building.
- The user wants to create a new repository or add a feature and needs a go/no-go check.
- The user asks "should I build this?", "is this worth it?", or "help me kill this idea".

Do not use it to review an existing spec (use the Goldfish Audit), to review code, or to implement the idea.

## Modes

Detect the mode from the request. If it is ambiguous, ask once. In a non-interactive run, state the assumed mode as an open risk instead of blocking.

| Mode | Use when | Question source |
| ------ | ---------- | ----------------- |
| `business` | Product, service, or startup idea | `CRITIC.md` → Business Questions |
| `repo` | New repo, feature, refactor, or tool for a codebase | `CRITIC.md` → Repo Questions |

For a hackathon or any hard deadline, run the **fast pass**: 3 critical questions, a one-demo MVP, and the "What will NOT be built" list. State the time box you used (for example, `fast pass, 10 min`).

## Protocol

Follow these steps in order. Read `CRITIC.md`, `ARCHITECT.md`, and `SCORECARD.md` before producing the final artifact.

1. **Collect input and evidence.**
   - Read the idea from the prompt or a provided file.
   - If the user provides supporting materials (notes, exports, links, or files), read them read-only and cite what they show. Do not browse the web to find evidence.
   - In `repo` mode, inspect the target repository read-only before asking questions: existing code, dependencies, issues, docs, and recent commits. Cite file paths or names.
   - If no idea is provided, ask for it in one question. Do not invent one.
   - Label anything you could not verify as an assumption.

2. **Run CRITIC (`CRITIC.md`).**
   - State the **kill assumption** in one sentence: the assumption that, if false, kills the idea.
   - Ask one question at a time with a recommended answer and the likely disqualifier behind it. Never dump the whole questionnaire.
   - Stop asking as soon as the kill assumption is confirmed or the answer leaves no viable path. Propose `REJECTED` or `PIVOT` immediately; do not ask the remaining questions. An early exit still produces the complete artifact, with unanswered questions recorded as open risks.
   - Ask at most 5 questions (3 in fast pass). A vague answer ("everyone", "I don't know") is recorded as an unvalidated assumption, not as evidence.
   - In a non-interactive run, list the unanswered questions as open risks instead of blocking.

3. **Run ARCHITECT (`ARCHITECT.md`).**
   - Define the minimum MVP: the smallest slice that proves the idea, reusing existing capabilities or boring tools first.
   - Include the mandatory **What will NOT be built** list.
   - Include the smallest experiment that can validate the kill assumption before building the MVP.

4. **Run SCORECARD (`SCORECARD.md`).**
   - Produce the artifact with mandatory YAML frontmatter (first block of the file) and the body sections defined there.
   - `viability_score` measures potential if the assumptions hold, not confidence; `evidence_level` records confidence separately.
   - Apply the verdict and consistency rules from `SCORECARD.md`. Never emit `APPROVED` with `evidence_level: assumptions`.

5. **Deliver the artifact.**
   - If the user named an output path, write the artifact only to that path.
   - Otherwise return it in chat and offer to save it. Recommended path: `specs/idea-eval.md`.
   - If the Navigator edits the idea or answers open questions, re-run from step 2 and overwrite the artifact only when asked.
   - Close with one handoff line: the verdict, the next step, and (if blocked) exactly what is missing.

## Hard Limits

- Do not write code, specs, tests, commits, or pull requests.
- Do not invent evidence, users, numbers, quotes, or repository facts. If you did not verify it, mark it as an assumption.
- Do not ask more than the maximum questions. Do not re-ask a question that was answered.
- Do not force all questions after the kill assumption is confirmed.
- Do not make the decision for the Navigator: deliver the verdict as a recommendation with the evidence behind it.
- Do not run web research by default; if the user wants market sizing (TAM/SAM/SOM, SWOT), state that it is out of scope for this skill.
- Do not treat the YAML verdict as an automatic gate; nothing enforces it unless the user's workflow chooses to.

## Anti-Patterns

- **Full questionnaire dump:** asking all five questions at once defeats the early-exit rule.
- **Evidence inflation:** turning guesses into `partial` or `validated`.
- **Approval by score:** emitting `APPROVED` because the number is high while the evidence is only assumptions.
- **Platform for v1:** multi-user, plugins, dashboards, or "future extensibility" before the core is proven.
- **Inventing a repo need:** claiming "this repo needs X" without pointing to a file, issue, or observed pain.
- **Spec review in disguise:** listing acceptance criteria or test plans; that belongs to Keel Nav Phase 1a/1b.

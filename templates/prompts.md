# Prompts

Copy-paste prompts for Idea Gatekeeper. Replace `<...>` with your details and add supporting materials when you have them. The skill replies in the language you use.

## Business idea

```text
Use Idea Gatekeeper on this business idea:
<describe the idea, user, current alternative, evidence, and constraints>

Supporting materials:
<optional: paste notes, list files or links, or write "none">
```

## Repository feature

```text
Evaluate this feature proposal for this repository with Idea Gatekeeper (repo mode):
<describe the feature and the observed pain; point to files or issues if you know them>
```

## Hackathon fast pass

```text
Fast pass: we have <N> minutes at a hackathon. Should we build <idea>?
```

## Non-interactive run

```text
Evaluate this idea with Idea Gatekeeper in non-interactive mode. Do not ask me questions; list unanswered questions as open risks and return the complete artifact.

<idea and evidence>
```

## Save the artifact

Add this line to any prompt:

```text
Write the artifact to specs/idea-eval.md.
```

## Specify the mode

If the mode is ambiguous, name it: `Evaluate this with Idea Gatekeeper in business mode: ...` or `Evaluate this with Idea Gatekeeper in repo mode: ...`.

## Try without installing

In an agent that can read URLs:

```text
Read these four files before answering:
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SKILL.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/CRITIC.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/ARCHITECT.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SCORECARD.md

Then apply Idea Gatekeeper to this idea: <your idea>
```

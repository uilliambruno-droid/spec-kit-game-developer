# Repo rules for agents

Working conventions for anyone editing this pack.

## Language

English only, in every file. No accented characters, no other-language fragments. The
pack is distributed as English source; the conversation with the user follows the user's
language.

## Skills

- One folder per skill: `skills/<name>/SKILL.md`, optional `scripts/` and `assets/`.
- Frontmatter: `name`, `description`, `version`, `license`, `platforms`, `metadata.tags`.
- `description` states the capability in one sentence, 60 characters or fewer, ending
  with a period, and does not repeat the skill name.
- Body: when to use, the procedure, the rules, what the skill never does.
- A skill must carry method, not only pointers to sibling skills.

## Adapters

- One page, the ten fields of `adapters/generic.md`.
- State the language required per submission field, separately.
- Add a line to "Known rejection causes" only from an observed failure.

## Templates

- Markdown, short, placeholders in angle brackets: `<like this>`.
- Every field optional for a project may be omitted; say so in the file.

## Rules that must survive edits

1. One change per iteration.
2. Evidence base declared per claim: notes, inspect, run.
3. No code and no internal identifier in an implementer prompt.
4. `Keep` is never empty.
5. Nothing is marked verified without executing the build.
6. Gates are proportional to risk.
7. Platform or engine detail belongs in an adapter, never in the core method.

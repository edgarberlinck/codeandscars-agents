# Contributing

## Adding or changing a skill

1. Create a dedicated directory using a short, descriptive kebab-case name.
2. Add a `SKILL.md` with YAML frontmatter containing:
   - `name`: stable skill identifier.
   - `description`: concise purpose and explicit activation conditions.
3. Write operational instructions, not vague aspirations.
4. Specify prerequisites, workflow, tool expectations, failure handling, and verification.
5. Update `SKILL_INDEX.md` and the skills table in `README.md`.
6. Add templates or references only when they materially help execution.
7. Do not embed credentials, secrets, unpublished personal content, or unnecessary personal data.

## Skill quality checklist

- Is the trigger specific enough to avoid accidental activation?
- Are destination rules explicit?
- Are approval boundaries clear?
- Does the skill distinguish proposals from confirmed decisions?
- Does it require verification after external writes?
- Does it explain what to do when a required tool is unavailable?
- Is it portable across agents, without assuming a particular tool name?
- Does it link to authoritative Notion records rather than duplicating changing schemas?

## Change management

When an established process changes, update the skill and the index in the same commit. Preserve useful rationale. If the new rule conflicts with an existing Notion instruction, resolve the conflict with the user rather than silently choosing one.

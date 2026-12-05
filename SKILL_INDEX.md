# Skill Index

This file is the routing table for agents using this repository. Match the user's intent to a skill, read that skill before acting, and follow its verification requirements.

| Skill | Path | Use when |
|---|---|---|
| Task management | `core/task-management/SKILL.md` | A task, reminder, commitment, follow-up, or future action is mentioned |
| Skill discovery | `core/skill-discovery/SKILL.md` | Starting a workflow that may be covered by this repository |
| Editorial routing | `notion/editorial-routing/SKILL.md` | Content is explicitly intended for the Código & Cicatriz newsletter |
| Members routing | `notion/members-routing/SKILL.md` | The subject is a course, mentoring offer, workshop, or member product |
| Editorial workflow | `editorial/editorial-workflow/SKILL.md` | Drafting, revising, approving, saving, or publishing newsletter content |
| Cover generation | `editorial/cover-generation/SKILL.md` | Creating a cover or illustration for a newsletter article |

## Routing precedence

1. If a future action exists, apply Task management regardless of the main workflow.
2. If the user explicitly says the material is for the newsletter, route it to Editorial.
3. If the material is a course, mentoring program, workshop, or premium member product, route it to Members.
4. If a request involves both an editorial article and a member product, keep separate records and link them only when useful.
5. If the destination is ambiguous and materially affects where content is saved, ask one concise clarification.
6. Read Cover generation before generating a newsletter cover. After generation, attach the final image to the matching Editorial record when the user has approved the article and the record is identifiable.

## General rule

Memory may remind an agent that this repository exists, but memory is not a substitute for reading the current skill file. Do not claim a skill was loaded unless its contents were actually retrieved in the current execution context.

# Code & Scars Agents

A shared, version-controlled library of operating skills for the Code & Scars editorial workflow and its AI agents.

The repository is the canonical source for reusable procedures. Notion remains the working knowledge base and content workspace; Todoist is the action and follow-up system; GitHub versions the skills.

## Principles

- Read the relevant skill before performing a covered workflow.
- Treat the current Notion records and database schemas as the source of truth for workspace-specific details.
- Never claim an item was saved, attached, published, or completed until the corresponding tool confirms success.
- Keep editorial newsletter content separate from member products, courses, and mentoring.
- Capture every actionable future task in Todoist.
- Approval to save a text is not approval to publish it externally.
- Keep skills concise, explicit, and portable across compatible agents.

## Skills

| Skill | Purpose | Trigger |
|---|---|---|
| [Task management](core/task-management/SKILL.md) | Capture actions and follow-ups in Todoist | Any commitment, task, reminder, or future action |
| [Skill discovery](core/skill-discovery/SKILL.md) | Find and load the relevant repository skill | Before any workflow covered by this repository |
| [Editorial routing](notion/editorial-routing/SKILL.md) | Route newsletter drafts and approved texts to the Editorial workspace | User identifies content as Código & Cicatriz newsletter material |
| [Members routing](notion/members-routing/SKILL.md) | Route courses, mentoring, workshops, and premium products to Members | User discusses member-facing products or programs |
| [Editorial workflow](editorial/editorial-workflow/SKILL.md) | Manage a newsletter text from idea through approval and publication | User develops or approves a newsletter article |
| [Cover generation](editorial/cover-generation/SKILL.md) | Generate article-specific illustrated covers and attach them to the matching record | User requests a cover or illustration for a newsletter article |

## Repository map

- `core/`: cross-project operating rules.
- `notion/`: Notion workspace routing and destination rules.
- `editorial/`: newsletter production procedures.
- `templates/`: reusable content templates.

## Notion destinations

- **Editorial home:** [Código & Cicatriz](https://app.notion.com/p/42dfcac433888145b9e7c0dee6992665)
- **Editorial database:** [Código & Cicatriz — Editorial](https://app.notion.com/p/42dfcac43388816c81ffce8724ad7d551)
- **Members database:** [Código & Cicatriz - Membros](https://app.notion.com/p/42dfcac43388819698ebd8958b24b502)
- **Cover-generation source rules:** [Gerar capas ilustradas da Código & Cicatriz](https://app.notion.com/p/42dfcac43388819e8f2ac7524ad7d551)

The Editorial database currently uses the properties documented in its Notion schema. The Members database currently uses Nome, Tipo, Status, Público, Preço sugerido, Prioridade, and Próxima ação. Always fetch the live schema before writing if property names or options may have changed.

## Using these skills

1. Discover the skill from `SKILL_INDEX.md`.
2. Read its complete `SKILL.md`.
3. Follow its workflow and verify every external write.
4. If a skill depends on changing Notion data, fetch the current page or database schema rather than relying on copied snapshots.
5. If a skill is missing or outdated, do not invent its contents. Flag the gap and create a Todoist task when follow-up is required.

## Maintenance

- Update the relevant skill whenever an agreed workflow changes.
- Keep this README and `SKILL_INDEX.md` synchronized.
- Record meaningful changes in Git commits.
- Do not copy private drafts or personal data into this repository. Store procedures, templates, and links, not the user's unpublished article text.
- Keep secrets, API keys, access tokens, and private credentials out of Git.

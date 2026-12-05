---
name: editorial-routing
description: Route content explicitly identified by the user as Código & Cicatriz newsletter material to the Notion Editorial workspace. Use when the user says a text, idea, draft, or post is for the newsletter.
---

# Editorial routing

## Destination

- Editorial home: https://app.notion.com/p/42dfcac433888145b9e7c0dee6992665
- Editorial database: https://app.notion.com/p/42dfcac43388816c81ffce8724ad7d551
- Cover instructions: https://app.notion.com/p/42dfcac43388819e8f2ac7524ad7d551

The Editorial database is the newsletter's publication pipeline. It is not the Members product catalog.

## Routing rules

1. Route only when the user identifies the material as newsletter content or the context makes that intent unambiguous.
2. Keep drafts in the conversation while they are being developed unless the user asks to save earlier.
3. When the user says the text is OK, approved, final, or otherwise authorizes saving, create or update the matching Editorial record.
4. Search for an existing record before creating a new one. Update the existing record when it is clearly the same article; do not create duplicates.
5. Preserve the approved text faithfully. Do not silently rewrite, shorten, or change its voice during storage.
6. Fetch the live Editorial database schema before creating or updating records if it is not already available in the current context.
7. Store the final cover in the record's `Arte / Capa` property or the current equivalent confirmed by the live schema.
8. Do not mark the article as published until the user confirms publication. Record publication date, channel, and URL only when known.

## Editorial stages

Use the database's current status options. The known workflow is:
- Ideia
- Rascunho
- Em edição
- Pronto para publicar
- Publicado
- Arquivado

Do not assume these options remain unchanged; fetch the current schema before writing.

## Approval boundary

"Está ok" or equivalent authorizes saving the approved text to the Editorial workspace. It does not authorize posting it to LinkedIn, Substack, Medium, or another external platform.

## Verification

After a write, verify the Notion response and return the saved record link. If the write fails, provide the draft in chat and clearly state that it was not saved.

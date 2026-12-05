---
name: editorial-workflow
description: Manage a Código & Cicatriz newsletter article through ideation, drafting, revision, approval, Notion storage, and publication metadata. Use when the user develops or approves newsletter content.
---

# Editorial workflow

## Editorial identity

The newsletter's stated premise is: "Escrevendo sobre o que acontece quando a teoria encontra a realidade."

Preserve the author's voice: sarcasm, acidity, humor, opinion, and original phrasing. Challenge weak arguments when useful. Do not imitate another writer or flatten the text into generic marketing language.

## Workflow

1. **Develop in chat.** Discuss ideas, structure, argument, and drafts. Preserve the user's original material and relevant context.
2. **Revise deliberately.** Distinguish editorial suggestions from changes the user has accepted. Do not treat a draft as approved merely because a revision was proposed.
3. **Wait for approval to save.** When the user says the newsletter text is OK, approved, final, or equivalent, use Editorial routing to save it to the correct Notion record.
4. **Preserve the approved version.** Save the complete final text without silently changing it.
5. **Cover.** When requested, use Cover generation. After successful generation, attach the final image to the same Editorial record using the live Notion schema and supported upload flow.
6. **Publication.** Only after the user confirms publication, update status and known publication metadata such as channel, date, and URL.

## Notion record handling

- Search for the article by title or distinctive phrase before creating a record.
- Fetch the live Editorial database/data-source schema.
- Reuse the existing record if it is the same article.
- Keep the article title, full text, status, channel, notes, cover, publication date, and URL in their corresponding current properties.
- Do not overwrite unrelated notes or metadata.
- If an article has no title yet, use a temporary descriptive title only if the database requires one; make clear it is provisional.

## Approval semantics

- "Está ok", "pode guardar", or equivalent: save the final text in Notion.
- "Gera a capa" or equivalent: generate the cover according to the Cover generation skill and attach it to the article record when identifiable.
- "Publica" is a separate external action and requires the user's explicit instruction and an available publishing integration.

## Verification

Verify both the page write and the image attachment. A generated image is not attached merely because it was created. If upload or attachment fails, preserve the generated asset where possible and report the exact unfinished step.

---
name: members-routing
description: Route courses, mentoring programs, workshops, premium products, and member-facing initiatives to the Código & Cicatriz - Membros Notion database. Use when planning or managing an offer for newsletter members.
---

# Members routing

## Destination

Members database: https://app.notion.com/p/42dfcac43388819698ebd8958b24b502

This database stores programs, mentoring, products, workshops, and premium initiatives for members. It is separate from the Editorial newsletter database.

## Routing rules

1. Use this destination for courses, programs, mentoring, workshops, premium products, and member initiatives.
2. Do not store a member product as a newsletter article merely because it was discussed in the same conversation.
3. Search for an existing record before creating a new one. Update the matching record when the subject is clearly the same.
4. Fetch the live data-source schema before writing. Do not assume property names or select options are unchanged.
5. Preserve the distinction between an idea, validation, development, pilot, active, and paused states using the current available options.
6. Do not invent a price, audience, priority, owner, or next action. Use only information supplied or agreed by the user.
7. When an initiative also produces a newsletter article, create or update a separate Editorial record and link the two only when useful.

## Known schema snapshot

The database was last inspected with these properties:
- Nome
- Tipo: Mentoria, Programa, Workshop, Produto
- Status: Ideia, Validação, Em desenvolvimento, Piloto, Ativo, Pausado
- Público
- Preço sugerido
- Prioridade: Alta, Média, Baixa
- Próxima ação

This is a reference snapshot only. Fetch the current schema before every write.

## Verification

Confirm the Notion write succeeded and return the record link. If access or write fails, do not claim the initiative was saved.

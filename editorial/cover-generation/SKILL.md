---
name: cover-generation
description: Generate and attach an illustrated editorial cover for a Código & Cicatriz newsletter article. Use whenever the user asks for a cover, header illustration, or article artwork.
---

# Cover generation

## Authoritative source

The original rules are maintained in Notion:
https://app.notion.com/p/42dfcac43388819e8f2ac7524ad7d551

Re-check that page if the user changes the visual identity or if this skill may be outdated.

## Fixed visual direction

- Format: horizontal 16:9, target 1920 × 1080 pixels.
- Style: comic-book / editorial animation with a contemporary graphic-novel finish.
- Linework: strong, clean black outlines; expressive drawing; stylized anatomy; caricatured but recognizable faces.
- Color and lighting: saturated palette, high contrast, cinematic lighting, vivid colors, deep shadows. Purple, magenta, orange, and blue may be used when they serve the scene; they are not mandatory.
- Composition: clear visual narrative, strong foreground subjects, and a detailed setting that reinforces the article's joke, conflict, or idea.
- Tone: humor, irony, and personality. The result should read as a comic panel, not a photograph with a filter.
- Text: include only when it contributes to the story, such as a speech bubble, sign, or short impact phrase. Use Portuguese unless the user requests another language. Keep it short and proofread.
- Recurring subjects: when the user and Lady appear, preserve their saved visual references. User: adult man with dark wavy hair, full dark beard and moustache with some gray. Lady: adult woman with wavy blonde hair, light eyes, oval face. Adapt clothing and expression to the scene.
- Thumbnail readability: one strong focal idea, readable at small size, without competing clutter.

## Creative process

1. Read the full article or understand its central idea.
2. Identify the strongest metaphor, conflict, joke, or situation.
3. Create an original scene that expresses the article. Do not automatically put the title in the image.
4. Include the user and Lady only when they improve the narrative; do not force them into every cover.
5. Use available saved visual references when the user or Lady is depicted.
6. Generate in the requested horizontal 16:9 format, targeting 1920 × 1080.
7. Check that the scene, composition, and any visible text match the article.

## Avoid

- Photorealism or photography-like filters.
- Generic 3D renders or corporate stock-image aesthetics.
- Childish, generic cartoon styling or oversimplified characters.
- Empty minimalism without narrative purpose.
- Long text, illegible lettering, random words, or irrelevant decoration.
- Repeating the same composition across articles. Keep the visual identity consistent but make every scene specific to its article.

## Inputs

Use the article text, title, or summary; the central visual metaphor; requested characters; exact speech-bubble/sign text if any; and composition constraints.

Ask one concise question only if an essential input is missing. Otherwise use creative judgment and generate.

## Attach to the article

After generation:
1. Identify the corresponding Editorial record. Search by article title or distinctive text if needed.
2. Fetch the current database schema and record.
3. Upload the generated image using the available Notion attachment/file-upload mechanism.
4. Update the record's `Arte / Capa` property or the current equivalent, following the live schema.
5. Verify the attachment appears on the intended record.
6. If the image cannot be uploaded or attached, state that it was generated but not attached. Never claim attachment without confirmation.

The original Notion page is authoritative if any visual instruction here conflicts with it.

---
name: seen-image
description: Image Generation with SEEN. Photos, edits, upscales and cut-outs with the model that fits the brief. Use when the user asks for this through SEEN, SEEN CONTENT or seencontent.com.
---

# Image Generation · توليد الصور

Photos, edits, upscales and cut-outs with the model that fits the brief.

## Before you start

SEEN must be connected through its MCP server (`https://mcp.seencontent.com/mcp`). If it is not, tell the user how to connect and stop.

## Tools

- `list_ai_models`
- `generate_photo` — Price a new photo, or an edit that starts from the customer's own photos, with a model from list_ai_models.
- `enhance_photo` — Price an upscale, background removal, skin enhancement, headshot, reimagine, style transfer or relight of one of the customer's own photos.
- `edit_photo_area` — Price an edit of chosen areas of one photo: change a part, move it, add text, relight, cut out, split into layers or export a vector file.
- `confirm_generation`
- `get_generation`

## How to work

1. Understand the brief. Keep the user's own words, language and dialect; do not translate or rewrite them.
2. Read the current choices (models, voices, styles) from SEEN instead of assuming them. They change.
3. Price the request with the matching tool. Nothing is generated or charged at this step.
4. Show the user the exact price in credits and wait for a clear yes. Never confirm a price the user has not seen.
5. Run it with `confirm_generation`, repeating that exact price.
6. Follow it with `get_generation` until it is completed or failed, then give the user the result link. Failed results are not charged.

## Rules

- Media is passed by id only: the user's own SEEN results, or files handed over with `upload_file`. Never pass a link.
- Consent stays with the person. For a cloned voice or a creator photo, give the user the SEEN page returned and wait; you cannot consent for them.
- If SEEN refuses a request, tell the user what it said. Do not retry with altered wording to get around it.
- Never buy credits or change the account. If the balance is too low, say so and point to https://www.seencontent.com/pricing.
- On-screen text, logos and brand names appear only when the user asks for them.

## Starter

> Create a product photo of a brass coffee pot on a marble counter, morning light, 4:5.

> أنشئ صورة منتج لدلّة نحاسية على رخام بإضاءة الصباح، بنسبة 4:5.

---
name: seen-dialect-voice
description: Arabic Dialect Voiceover with SEEN. Scripts read in the dialect they were written in, never switched. Use when the user asks for this through SEEN, SEEN CONTENT or seencontent.com.
---

# Arabic Dialect Voiceover · التعليق الصوتي باللهجات العربية

Scripts read in the dialect they were written in, never switched.

## Before you start

SEEN must be connected through its MCP server (`https://mcp.seencontent.com/mcp`). If it is not, tell the user how to connect and stop.

## Tools

- `generate_voiceover` — Price a spoken read of an exact script. Call once without a voice to get the voices.
- `lipsync_video` — Price a talking video from one photo or video of a person plus a script with a voice, or one voice recording. Call once without a model to get models and voices.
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

> Read this Egyptian-dialect script as a friendly radio spot.

> اقرأ هذا النص باللهجة المصرية كإعلان إذاعي ودود.

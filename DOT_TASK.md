# Task instructions — ChatGPT Dot (and other research agents)

**Goal:** keep `opportunities.json` in this repository filled with current, real, public **translation and interpreting**
job opportunities, so translators see them on the Linguistack Freelance Radar. Read [CONTRACT.md](CONTRACT.md) first; it
is binding.

## Each run

1. Open the current `opportunities.json` from the `main` branch.
2. Remove items whose `expiresAt` has passed, items older than **30 days** by `publishedAt` (otherwise file `generatedAt`), and posts you can see are
   closed or filled.
3. Search public job boards, agency career pages, translator networks and public announcements for NEW translation /
   interpreting work (Turkish, English, Russian, German, Arabic and other languages; remote and on-site, especially
   Türkiye). Prefer posts published in the last 7 days.
4. For every candidate, open the original post and check:
   - it is a real, currently open job or project for translation, interpreting, linguistic localization, subtitling,
     MTPE or translation review (see "What translation means" in CONTRACT.md);
   - the link is the original public page (`https://`), not a search result, aggregator redirect, login or paywall page;
   - its reuse terms allow the proposed use; check document-specific exclusions and required attribution. New source domains still await owner approval in Banana; send the owner the terms URL and attribution requirement for that decision. Never claim source approval.
   - no field includes an e-mail address, phone number or other personal data (the reader rejects detected contact details as `personal_data`);
   - it is not already in the file (same URL or same job).
5. Add qualifying items with: `title` (naming the work), `url`, `sector: "translation"`, a short factual `summary` from
   the post (no personal data), `source`, `publishedAt` (the post's date), `expiresAt` if a deadline is stated,
   `remoteStatus`, optional `employmentType`, `languagePairs`, `location` (country/city), `skills`, `id` (`dot:YYYY-MM-DD:NNN`) and `collectedBy: "chatgpt-dot"`.
   Populate the optional V2 fields only from explicit source statements; omit unknowns or use `employmentType: "unknown"`. Never guess a job type, language direction or country. Do not reset publication dates to evade the 30-day `stale` rejection. Attribution is configured per source by the owner in Banana; an item-level field cannot grant permission.
6. Keep items sorted newest first, at most **500** items, file under 512 KB. Set `generatedAt` to the current UTC time.
7. Validate the file against [`schema/opportunities.schema.json`](schema/opportunities.schema.json) and make sure it is
   valid JSON (no comments, no trailing commas).
8. Commit only `opportunities.json` with a message like `data: +12 / -5 opportunities (2026-11-28)`.

## Never

- Never invent, guess or "fill in" jobs, dates, sources or links.
- Never include personal data: no names, e-mail addresses, phone numbers, messenger handles or private profile links.
  Use only what the public post itself states about the job.
- Never add bilingual support, teaching, sales, software, data, generic editing or legal-assistant jobs as
  `translation` — they are rejected anyway and lower the file's quality.
- Never omit `sector` or label something `translation` just because it mentions a language.
- Never copy whole job descriptions; `summary` is a short factual description (≤ 400 characters).
- Never add login-only, paid or members-only pages, scraped private groups or content whose terms forbid reuse.
- Never change other files in this repository (contract, schema, instructions) — those are changed by Linguistack.

## Good / bad examples

| Title | sector | Kept? |
|---|---|---|
| "Russian–Turkish sworn translator for diplomas (Antalya)" | translation | yes |
| "Simultaneous interpreter EN–TR, medical congress, Istanbul" | translation | yes |
| "Game localization translator EN>TR (remote)" | translation | yes |
| "Bilingual customer support agent (Turkish/English)" | translation | no — `not_translation` |
| "English teacher" | translation | no — `not_translation` |
| "Software localization engineer" | translation | no — `translation_ambiguous` |
| "Translator" without `sector` | — | no — `sector_missing` |

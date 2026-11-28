# Data contract — `opportunities.json` (version 1)

This file is the only interface between research agents and the Linguistack Freelance Radar. Linguistack reads
`https://raw.githubusercontent.com/kemalistil/linguistack-radar-sources/main/opportunities.json` server side, validates it
and shows qualifying items on the public showcase next to its own cards. It never writes to this repository, never stores
the items in its database and never sends them to members or Telegram.

Machine-readable schema: [`schema/opportunities.schema.json`](schema/opportunities.schema.json).

## Shape

```json
{ "version": 1, "generatedAt": "2026-11-28T08:00:00Z", "items": [ { … }, … ] }
```

- `version` must be `1` (any other value: the whole file is ignored).
- `items`: at most 500 are read; keep the file under **512 KB**.
- The file must be plain UTF-8 JSON (no comments, no trailing commas).

## Item fields

| Field | Required | Rule |
|---|---|---|
| `title` | yes | 3–200 characters. Must name the work (e.g. "Russian–Turkish sworn translator", "Simultane tercüman"). Markup is removed. |
| `url` | yes | The ORIGINAL public post. `https://` only; no login/paywall pages, no credentials, no IP or local addresses. Tracking parameters (`utm_*`, `fbclid`, `gclid`, `ref` …) and `#fragments` are removed by the reader. |
| `sector` | yes | A taxonomy id from the schema enum. Never omit it; the reader does **not** default it. Use `translation` only for translation work (see below). |
| `summary` | no | ≤ 400 characters of the job's own text. Used only for the translation check; never shown. |
| `id` | no | `[A-Za-z0-9._:-]{1,120}`, unique in the file. Recommended form: `dot:YYYY-MM-DD:NNN`. |
| `source` | no | Display name of the site (≤ 80). Default: the link's domain. |
| `skills` | no | Up to 5 taxonomy skill ids, e.g. `sworn_translation`, `interpreting`, `localization`, `subtitling`, `document_translation`, `proofreading`, `post_editing`. |
| `remoteStatus` | no | `remote`, `onsite`, `hybrid` or `unknown`. |
| `publishedAt` | no | ISO date of the post (not the date you found it). More than one day in the future → rejected. |
| `expiresAt` | no | ISO deadline/closing date. Past → rejected; also re-checked while cached. |
| `collectedBy` | no | Agent name (e.g. `chatgpt-dot`); never shown. |

Unknown extra fields are ignored.

## What "translation" means (checked by the reader, deterministic)

An item with `"sector": "translation"` is kept only if its own title (or the start of its summary) is:
translation, sworn/certified/document/technical/legal/medical translation, interpreting (simultaneous, consecutive,
conference, court), linguistic localization, subtitling/subtitle translation, transcreation, machine-translation
post-editing (MTPE) or proofreading/review of translations.

It is **not** translation when the job is something else that merely needs a language or mentions translation:
bilingual customer support, call centre, sales, language teaching/tutoring, software/engineering (including
"localization engineer"), data analysis or "data interpretation", generic editing/copywriting/content writing, legal
assistant/notary/apostille work, virtual assistant, project management. Such items are rejected (`not_translation`), and
mixed titles ("Customer support with translation tasks") are rejected as `translation_ambiguous`.

## Other reader rules

- Duplicates (same normalized URL or same `id`) are skipped; a URL Linguistack already shows is not repeated.
- Display permission is per source domain: an item appears only if Linguistack has verified that domain and allowed
  public link cards. New domains appear in the Linguistack operator panel for review.
- Only sectors active in Linguistack are shown (currently: translation only). Other sectors are accepted but not shown.
- The page shows link cards only: title, source, sector tags, date, original link.
- Cache: the file is re-read about every 30 minutes (ETag supported). If it cannot be read or is invalid, the last good
  copy is used for up to 24 hours. A broken file never breaks the Linguistack page.

## Rejection reasons (shown to the Linguistack operator as counts)

`not_object`, `title`, `url`, `id`, `sector_missing`, `sector`, `not_translation`, `translation_ambiguous`, `date`,
`future_date`, `expired`, `duplicate`. File-level: `EXTERNAL_FEED_JSON_INVALID`, `EXTERNAL_FEED_SCHEMA_INVALID`,
`EXTERNAL_FEED_VERSION_UNSUPPORTED`, `SAFE_FETCH_TOO_LARGE`, `SAFE_FETCH_TIMEOUT`, `SAFE_FETCH_STATUS`.

## Changes to this contract

The contract is versioned. A breaking change needs a new `version` value and a matching Linguistack release; additive
optional fields can be added in version 1 (the reader ignores unknown fields).

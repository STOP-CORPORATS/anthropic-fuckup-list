# THE ANTHROPIC FUCKUP TRACKER

Sourced timeline of Anthropic incidents by Ibby Benali ([@IbbyBenali](https://x.com/IbbyBenali)).

The page loads `incidents.json` at runtime.

## Add an incident

1. Open `incidents.json`.
2. Append a new object to the `incidents` array. Keep the existing incident text unchanged.
3. Update `lastUpdated` to the current date (`YYYY-MM-DD`).
4. Commit and push to `main`.

Each incident needs `id`, `date`, `endDate`, `dateLabel`, `title`, `summary`, `category`, `status`, `tags`, `response`, and `sources` (`label` and `url`).

An incident may also include an optional `updates` array of later developments: `{ "date": "YYYY-MM-DD", "note": "...", "sources": [{ "label": "...", "url": "..." }] }`. The page still loads incidents that omit `updates`. New incidents are dated from `date`. If `endDate` is later than `date` and `updates` is missing, the page treats `endDate` as one later update.

Live site: https://anthropicfuckups.stopcorporats.com/

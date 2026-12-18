# Fact of the Day

A small static dashboard that surfaces obscure trivia facts, refreshed
every 3 days, drawn from a curated pool spanning technology, science,
history, geography, biology, mathematics, and language.

## Features

- **Curated picks every 3 days** — a GitHub Actions job runs on that cadence
  and selects 6 new facts from `data/facts-pool.json`, avoiding recent
  repeats, and writes the result to `data/daily.json`.
- **Randomize** — the 🎲 button on the dashboard picks a fresh fact on
  demand from the pool (respecting the active filter).
- **Category / domain filter** — filter by broad category (Technology,
  Science, History, Geography, Biology, Mathematics, Language) and then by
  a specific domain within it (e.g. Space, World History, Animal Biology,
  Famous Problems, Etymology). The choice is remembered in the browser, so
  the dashboard stays focused on that domain until you change it.
- **Estonian translation** — every fact ships with a pre-written Estonian
  translation. The EN/ET toggle switches the whole dashboard's language
  instantly, no external API calls required.
- **Email notification** — a Claude scheduled task checks in a few hours
  after each refresh and emails a summary of the new picks (see
  "Email notifications" below).

## Project structure

```
index.html              Dashboard markup
css/style.css            Styling (light/dark aware)
js/app.js                 Client-side logic (filtering, randomize, translation)
data/facts-pool.json     The full curated fact pool (source of truth)
data/daily.json          Current 6 selected fact IDs (auto-generated)
data/history.json        Rolling window of recently-used fact IDs (auto-generated)
scripts/select-daily-facts.js   Node script that picks the current facts
.github/workflows/daily-fact-update.yml   Scheduled job that runs the script every 3 days
```

## Running locally

Static files with `fetch()` calls need to be served over HTTP (not opened
directly as `file://`):

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Hosting on GitHub Pages

This repo ships two workflows:

- `.github/workflows/daily-fact-update.yml` — picks 6 new facts every 3
  days and commits `data/daily.json` / `data/history.json`.
- `.github/workflows/deploy-pages.yml` — republishes the site to GitHub
  Pages on every push to the default branch (so it also fires right after
  the fact-update job commits).

GitHub Pages only publishes for free on **public** repositories (private
repos need a paid GitHub plan). Two settings have to be flipped once by a
repo admin in the web UI — they can't be set via the GitHub API tools used
to build this:

1. **Settings → General → Danger Zone → Change visibility → Make public.**
2. **Settings → Actions → General → Workflow permissions** — select "Read
   and write permissions" so the fact-update job can commit its updates.
3. The first run of `deploy-pages.yml` will attempt to enable Pages itself
   (via `actions/configure-pages`) with source "GitHub Actions". If that
   step fails, enable it manually once at **Settings → Pages → Build and
   deployment → Source → GitHub Actions**, then re-run the workflow.

After that, every push (including the automated fact update) will
redeploy the live site automatically. You can also trigger either workflow
manually from the **Actions** tab ("Run workflow").

## Email notifications

A Claude Code Remote scheduled task (not a GitHub Action, so it needs no
secrets in this repo) fires a few hours after each `daily-fact-update.yml`
run. It checks that `data/daily.json` is current, emails a summary of the
new picks, and if the GitHub Actions run was delayed or failed, retries a
couple of times before falling back to a manual `workflow_dispatch` and an
email either way. Manage or cancel it from the Claude session that created
it (list/update/delete the scheduled task named "Fact of the Day email").

## Adding more facts

Append new entries to the `pool` array in `data/facts-pool.json`:

```json
{ "id": "geo-11", "category": "geography", "tag": "mountains", "en": "...", "et": "..." }
```

- `category` must be one of: `technology`, `science`, `history`,
  `geography`, `biology`, `mathematics`, `language`.
- `tag` is a finer-grained domain label used for the sub-filter (e.g.
  `space`, `world-history`, `animal-biology`). Reuse an existing tag or
  introduce a new one — the UI picks up tags automatically.
- `id` must be unique.

The selection script will start including new facts in its rotation
automatically.

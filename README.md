# Burmese Daily

A Burmese-language news page: a breaking-news ticker on top, brief headlines in a one-third column, and full stories with photos in the other two-thirds — Myanmar news and global news, plus a compact US immigration "recent updates" block sourced only from official US Government pages (USCIS, DHS, Department of State, USA.gov).

## What's in this package

- `index.html` — the whole page. The current edition's stories are baked into it; the breaking ticker and latest-headlines list also refresh live in the visitor's browser from the source feeds (AP, CNN, Fox News, BBC News, Reuters — via public RSS proxies, with in-browser Burmese translation and a per-item English fallback if translation fails).
- `assets/` — the photos used by the current edition's stories.
- `vercel.json` / `package.json` / `.nvmrc` — Vercel-ready static configuration (no build step; the repo root is the output directory).

Every story links to its original article on the outlet's own domain (apnews.com, cnn.com, foxnews.com, bbc.com, reuters.com; news.un.org for UN News).

## Deploy on Vercel

1. In Vercel, **Add New → Project** and import this repository.
2. Framework preset: **Other**. Build command: none. Output directory: `.` (already set in `vercel.json`).
3. Deploy. Every push to `main` redeploys automatically.

## Updating the edition

Replace the story content in `index.html` (and add any new photos to `assets/`), commit, and push — Vercel redeploys on push.

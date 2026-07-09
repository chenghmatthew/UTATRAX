# UTA TRAX Station Cost Explorer

An interactive cost-scenario tool for UTA TRAX station improvements, prepared by Kimley-Horn. Users select stations and upgrade types (customer experience, level boarding, deck/pavers, canopies) to build, save, and compare cost scenarios — as a checklist, a decomposition tree diagram, or a condensed summary table.

**Live tool:** https://chenghmatthew.github.io/UTATRAX/

## What's in this repo

| File | Purpose |
|------|---------|
| `index.html` | The entire tool — a single self-contained HTML file (no other assets or dependencies) |

> If your file is named `Station Cost Explorer - StoryMap Embed.html`, rename it to `index.html` so the Pages URL above works without a filename in it.

## Features

- **Three views** — list, decomposition tree diagram, and summary table
- **Two groupings** — by upgrade type or by station
- **Scenario building** — check items in any view; totals, per-type breakdown, and a running list of selected improvements update live
- **Saved scenarios** — name, save, and compare scenarios side by side on a shared scale
- Selections and saved scenarios persist in each viewer's browser (localStorage); nothing is sent to a server

## Hosting with GitHub Pages

1. Repo **Settings → Pages**
2. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`
3. Save — the site publishes at `https://chenghmatthew.github.io/UTATRAX/` within a few minutes

## Embedding in an ArcGIS StoryMap

1. In the story builder, click **+** → **Embed**
2. Paste the live URL above
3. Set the embed to **Large / Full width** and allow ~700–800 px of height

## Data

Costs come from the *Station Prioritization* workbook ("Stations and Costs Calculated" tab): 96 station–improvement combinations across 52 TRAX stations, calculated as **Unit/Base Cost × Added Cost % × Attribute**. To update costs, regenerate the tool from the updated workbook and replace `index.html`.

---

Kimley-Horn · Expect More. Experience Better.

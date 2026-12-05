# GitHub Pages Directory

A small, dependency-free static gallery of curated GitHub Pages sites published from
[TheRealMarcusChiu](https://github.com/TheRealMarcusChiu)'s repositories, grouped
by category with a preview screenshot for each site. Search, a multi-select
**Category** dropdown and a Finder-style **Sort by** control share one row on desktop;
the gallery is ordered by *Recently created* (default), *Recently updated* or
*Category*. Each tile shows just the screenshot, category (with the repository's
created date, `YYYY-MM-DD` UTC, right-aligned on the same row) and title; clicking it opens
an expanded details card with every field and the site and GitHub links.

> **Snapshot caveat:** `data/sites.json` is a static snapshot dated **2026-12-05**
> (67 entries). It is not automatically synced. Membership means the repository is
> public and has GitHub Pages configured according to the authenticated GitHub Pages
> API owner inventory — not that the page was reviewed or looks finished. The account
> homepage is included; this directory's own repository is not.
>
> **Curated scope:** the listing is not exhaustive. The owner inventory retrieved
> 2026-12-05T06:09:15Z has 74 public repositories with Pages, 73 excluding
> this directory: 67 are listed, and only `afterimage`, `cwe-triage-lab`, `cwe-triage-lab-v2`,
> `eol-ledger-static`, `mesh-radio-academy`, and `oscilloscope-specs-lab` are deferred, not cards.
>
> **Screenshots:** `assets/previews/<repo>.webp` are 1365×900 viewport previews
> (top of the page only, not full-page). Capture dates vary by entry and are stored
> per site as `screenshotCapturedOn`: 40 of the original 41 were captured on **2026-10-18**;
> `bandwidth-compare` (one of the original 41) was re-captured on **2026-10-19**, and the
> four added in this refresh were captured on **2026-10-19**, as were the two later
> additions (`zfs-layout-lab`, `vram-fit-map`) and the final addition
> (`display-decision-lab`); the newest addition (`ups-topology-guide`) was captured on
> **2026-10-20**, as were the two latest additions (`inside-the-machine`,
> `boba-passport`); the most recent addition (`homelab-rack-atlas`) was captured on
> **2026-10-21**, and the two current additions (`Griefcase`, `bit-atlas`) on
> **2026-10-28**; `Griefcase` was re-captured on **2026-10-30**, as was the 2026-10-30
> addition (`inside-neural-engine`), and the 2026-11-06 addition (`guitar`) on
> **2026-11-06**, as was the 2026-11-07 addition (`aleph-quest`, captured at
> 2026-11-06T22:28:03Z), and the later 2026-11-07 addition (`baking`) on **2026-11-07**,
> and the 2026-11-11 addition (`scribes-labyrinth`) on **2026-11-11**,
> and the 2026-11-14 addition (`neural-space`) on **2026-11-14**,
> and the 2026-11-15 addition (`dev-board-atlas`) on **2026-11-15**,
> as was the later 2026-11-15 addition (`home-assistant-explorer`); the latest 2026-11-15
> addition (`yt2tab`) instead uses a user-supplied screenshot received on 2026-11-15, whose
> `screenshotCapturedOn` records that received date (actual capture time unknown); the newest
> 2026-11-15 addition (`mission-systems-lab`) was captured on 2026-11-15, and the 2026-12-05
> addition (`window-snake`) on **2026-12-05**, as were the later 2026-12-05 additions
> (`tidelight`, `jellyfish-observatory`)
> — 40 previews dated 2026-10-18, 8 dated 2026-10-19,
> 3 dated 2026-10-20, 1 dated 2026-10-21, 1 dated 2026-10-28, 2 dated 2026-10-30,
> 2 dated 2026-11-06, 1 dated 2026-11-07, 1 dated 2026-11-11, 1 dated 2026-11-14, 4 dated 2026-11-15, 3 dated 2026-12-05, 67 in total. They are local static images, not live views — the
> live sites may have changed since.
>
> **Notes on the 2026-10-19 additions:** `confluence-obsidian-quartz` answers HTTP 200
> but serves a raw RSS feed (`application/rss+xml`), not a styled site, so its title is
> *Quartz Feed · /var/log* and its preview shows the raw feed.
> `wiki-viewer` rendered its empty state (`0 shown`) at capture time, hence
> *Wiki Viewer · Empty Garden*.
>
> **Note on the latest 2026-10-20 additions:** `boba-passport` is a local-first journal
> that keeps entries in the visitor's browser, so its preview shows the fresh
> *No entries yet* state a first-time visitor sees.
>
> **Notes on the 2026-10-30 update:** `inside-neural-engine` is an interactive explainer
> of how Apple silicon's CPU, GPU and Neural Engine share machine-learning work (Core ML
> placement, unified memory, matrix math, local LLMs); it explains, it does not benchmark.
> `Griefcase` keeps its repository id, case and URL; its display title *greifcase* is the
> owner's own spelling, and its refreshed preview shows the page's single quote.
>
> **Note on the 2026-11-06 update:** `guitar` (*Guitar*) is a musical recording artwork
> with gold canvas strings and audio controls.
>
> **Note on the 2026-11-07 update:** `aleph-quest` (*Aleph Quest*) is an original,
> browser-only Biblical Hebrew exploration RPG, listed in Games & Simulations and also in
> Faith & Bible Study. Its preview shows actual live gameplay, the Letter Grove world with
> the player, paths and a building, not a title or menu screen. The game itself stays frozen
> at its published release `v0.1.0`
> (`dcb5fc0509a3156dd58f2bf53eca946a9d614180`); this listing does not change it.
>
> **Note on the later 2026-11-07 update:** `baking` (*Matcha Chiffon Cake*) is listed in
> Personal & Portfolio, with a preview captured from the live page on 2026-11-07.
>
> **Note on the 2026-11-11 update:** `scribes-labyrinth` (*The Scribe’s Labyrinth*) is an
> original, browser-only pixel-art adventure for beginning readers of pointed Biblical
> Hebrew, with a walkable three-area city and a codex. Like `aleph-quest`, it is listed in
> Games & Simulations and also in Faith & Bible Study. Its preview shows the live page's
> fresh default state (the map with Neri and the owl), captured on 2026-11-11.
>
> **Note on the 2026-11-14 update:** `neural-space` (*Neural Space*) is listed in
> Tech & Learning, with a preview of the live page's default state captured on 2026-11-14.
>
> **Note on the 2026-11-15 update:** `dev-board-atlas` (*Dev Board Atlas*) is listed in
> Tech & Learning, with a preview of the live page captured on 2026-11-15.
>
> **Note on the later 2026-11-15 update:** `home-assistant-explorer` (*Home Assistant
> Explorer*) is a sourced Home Assistant catalog with interactive home simulations, listed in Tech & Learning, with a preview of the live page captured on 2026-11-15.
>
> **Note on the latest 2026-11-15 update:** `yt2tab` (*yt2tab · Audio to Tab*) is listed in
> Tech & Learning. Its preview is a user-supplied screenshot received on 2026-11-15 showing
> actual transcription output (the Tab view for `guitar.mp4` in standard tuning, with amber
> notes), not a fresh viewport capture; its actual capture time is unknown. Its record carries
> `screenshotDateKind: "received"`, so its alt text and details card label the date as received
> and say the actual capture date is unknown.
>
> **Note on the newest 2026-11-15 update:** `mission-systems-lab` (*Mission Systems Lab*) is
> listed in Tech & Learning, with a preview of the live page captured on 2026-11-15. Listing
> it does not certify its CI or any finished hardware.
>
> **Note on the 2026-12-05 update:** `window-snake` (*Window Snake*) is Snake played in the
> illuminated windows of a photographic skyscraper, listed in Games & Simulations, with a
> preview of the live page captured on 2026-12-05.
>
> **Note on the later 2026-12-05 update:** `tidelight` (*Tidelight*) is an interactive
> Three.js beach simulation, listed in Games & Simulations, and `jellyfish-observatory`
> (*Jellyfish Observatory*) is a browser jellyfish aquarium, listed in Art & 3D and, like
> every Art & 3D site, also in Personal & Portfolio. Both previews are reduced-motion
> captures of the live pages taken on 2026-12-05.
>
> **Repository dates:** each entry's `createdAt` / `updatedAt` are the GitHub
> repository `created_at` / `updated_at` values from the authenticated GitHub REST API.
> The 55 entries before `guitar` use one owner Pages inventory, retrieved
> 2026-10-30T03:36:12.974716+00:00 (still `repositoryDates.retrievedAt`), and have not been
> refreshed since; only `guitar` uses the newer retrieval of 2026-11-06T23:19:41.913647+00:00,
> only `aleph-quest` uses the newer retrieval of 2026-11-07T00:37:46.850265+00:00,
> only `baking` uses the newer retrieval of 2026-11-07T07:54:25.397992+00:00,
> only `scribes-labyrinth` uses the newer retrieval of 2026-11-11T00:55:03.898738+00:00,
> only `neural-space` uses the newer retrieval of 2026-11-14T22:33:31.807594+00:00,
> only `dev-board-atlas` uses the newer retrieval of 2026-11-15T18:20:25Z,
> only `home-assistant-explorer` uses the newer retrieval of 2026-11-15T18:40:06Z,
> only `yt2tab` uses the newer retrieval of 2026-11-15T18:50:57Z,
> only `mission-systems-lab` uses the newer retrieval of 2026-11-15T21:52:09Z,
> only `window-snake` uses the newer retrieval of 2026-12-05T05:10:24Z,
> and only `tidelight` and `jellyfish-observatory` use the newer retrieval of 2026-12-05T06:09:15Z.
> They are repository metadata, not page-content dates — `updated_at` moves on any repository
> update (pushes, settings, description). They are stored statically; the page makes
> no GitHub API calls.

## Structure

```
index.html              Page markup
assets/styles.css       Warm editorial dark theme (Newsreader + JetBrains Mono)
assets/app.js           Loads data/sites.json, renders the gallery, search, category dropdown + sort
assets/previews/*.webp  67 local 1365×900 preview screenshots, capture date per entry
data/sites.json         The inventory (see below)
tests/verify.mjs        Dependency-free checks
```

All paths are relative, so the site works at a repository subpath such as
`https://git.marcuschiu.com/github-pages-directory/`. The only remote resource is the
Google Fonts stylesheet for Newsreader and JetBrains Mono (with Georgia / system
monospace fallbacks). No CDNs, third-party images, runtime GitHub API calls, or analytics.

## Local preview

The page fetches `data/sites.json`, so serve the folder over HTTP rather than
opening `index.html` directly:

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```

To check the repository-subpath behaviour, serve the parent directory instead and
open `http://localhost:8000/github-pages-directory/`.

## Sorting and filtering

- **Recently created** (default) shows every unique site once in a single *All sites*
  section, by descending repository `createdAt` (GitHub `created_at`); ties go to
  repository name, then source order — never `updatedAt` or screenshot dates.
- **Recently updated** uses the same single section by descending `updatedAt`; ties
  fall back to `createdAt`, then repository name, then source order. Sorting works on
  copies; `data/sites.json` order is never changed.
- **Category** shows the original category sections in source order, with secondary
  (`alsoIn`) cards as before.
- The **Category** dropdown is a disclosure button over a labelled group of
  checkboxes (with member counts). No boxes checked means every category; checked
  boxes combine with OR, and search narrows the result further (AND) in every sort
  mode. Escape, Tab-away or a click outside closes it; arrow keys, Home and End move
  between options; *Show all categories* clears the selection.
- Counts and the empty/reset state (*Clear search*, *Show all categories*) work the
  same in every mode. Every card shows its category labels; the repo dates and the
  preview capture date are in its details card.

## Tiles and details

Each tile is one `<button>` (inside the tile's `<h3>`, since a button may only hold
phrasing content) wrapping the screenshot, a meta row (category on the left, wrapping in
full; the repository `createdAt` as a native `<time>` showing its UTC day at the right)
and the title, so clicking or tapping anywhere on the tile, or pressing Enter/Space on
it, opens the details card. The tile holds no links, slug, updated date or capture date;
an invalid `createdAt` is omitted rather than shown malformed.

The details card is one native modal `<dialog id="site-details">`, reused for every
site and refilled on each open. It shows the preview at full width, the
primary/secondary categories, the title, the full Pages URL with a *Visit website*
link, the repository name with a *GitHub repo* link, the repository created/updated
dates (GitHub metadata, not page-content dates) and the preview capture date (a
static capture, not a live view). Esc, the *Close details* button or a click on the
backdrop close it; focus returns to the tile, and the page behind is inert and does
not scroll while it is open, so search, category, sort and scroll position are kept.

## Verify

```sh
node tests/verify.mjs
# include the browser checks (needs Playwright + Chromium somewhere on disk):
PLAYWRIGHT_MODULE=/path/to/node_modules/playwright REQUIRE_BROWSER=1 node tests/verify.mjs
```

Without Playwright the browser stage prints `SKIP`; `REQUIRE_BROWSER=1` turns that
into a failure.

Checks include: exactly 67 unique entries (names, Pages URLs, repository URLs,
titles, screenshots); HTTPS-only links and correct repository URLs; no
`github-pages-directory` self-entry; every repository in its expected primary
category exactly once, with exactly the expected `alsoIn` secondary memberships; each screenshot path is relative and points at an existing 1365×900
WebP with no orphans (all complete, non-blank lossy VP8), each entry's required `screenshotCapturedOn` (exact per entry: 2026-10-18 for 40 of the original 41, 2026-10-19 for the re-captured `bandwidth-compare`, the four additions, the two later additions and the final addition, and 2026-10-20 for the newest addition `ups-topology-guide` and the two latest additions `inside-the-machine` and `boba-passport`, and 2026-10-21 for the most recent addition `homelab-rack-atlas`, 2026-10-28 for the current addition `bit-atlas`, 2026-10-30 for the re-captured `Griefcase` and the 2026-10-30 addition `inside-neural-engine`, 2026-11-06 for the 2026-11-06 addition `guitar` and the 2026-11-07 addition `aleph-quest`, 2026-11-07 for the later 2026-11-07 addition `baking`, 2026-11-11 for the 2026-11-11 addition `scribes-labyrinth`, 2026-11-14 for the 2026-11-14 addition `neural-space`, and 2026-11-15 for the 2026-11-15 addition `dev-board-atlas`, the later 2026-11-15 addition `home-assistant-explorer` and the newest 2026-11-15 addition `mission-systems-lab`, and 2026-12-05 for the 2026-12-05 addition `window-snake` and the later 2026-12-05 additions `tidelight` and `jellyfish-observatory`, plus the received date, not a capture date, of the latest 2026-11-15 addition `yt2tab`'s user-supplied screenshot); relative asset paths; only the Google Fonts stylesheet as a
remote resource; no HTML-injection APIs; and accessibility basics (lang, landmarks,
labelled search, category dropdown and checkbox group, alt text, focus styles, reduced motion,
tap targets) plus the snapshot disclaimers in the meta description, footer and this README.
The masthead is just the eyebrow and title, with no result-status line; each control is
one outlined field with its short uppercase label inside, before the active value. The exact
names, titles and source order are pinned, and every entry must carry valid ISO 8601
UTC `createdAt` ≤ `updatedAt` ≤ its own retrieval time, matching the retrieved GitHub
values; the `guitar`, `aleph-quest`, `baking`, `scribes-labyrinth`, `neural-space`, `dev-board-atlas`, `home-assistant-explorer`, `yt2tab`, `mission-systems-lab`, `window-snake`, `tidelight` and `jellyfish-observatory` records are pinned exactly and the deferred repositories must stay
unlisted; the page must offer a labelled *Sort by* select defaulting to *Recently created*.

The browser stage serves the folder under `/github-pages-directory/` and, at desktop
(1365×900) and phone (360×740 and 390×844) sizes, checks the default *Recently created* order on
load, all three sort modes (global descending order with tie-breakers, plus a
tied-`created_at` fixture; category sections and members), multi-category checkbox +
search composition in every mode, zero results and both reset buttons, the dropdown
(open/close, Escape, Tab-away, outside click, focus return, checked states, arrow
keys), tile structure (one h3-wrapped dialog button around image, category, created
date and title, with no links or other metadata, every tile's date matching its
`createdAt`, and unchanged category/title styles), the details
dialog for all 67 sites (every field, link and date, layout and a 44px close button),
real clicks/taps on the image and card background, Enter/Space, focus trap and
restore, Esc/close button/backdrop closing, inert filters, the scroll lock, and the
*Visit website* and *GitHub repo* links navigating, in-field labels (SEARCH, CATEGORY, SORT BY) with gold chevrons on the two menus,
controls on one row on desktop, no horizontal overflow (menu open or closed),
and no console errors, failed requests or off-site requests besides Google Fonts.

## Data format

`data/sites.json` has `snapshotDate`, `screenshots` (size, format and
`captureDatePolicy: "per-entry"`),
`repositoryDates` (source and aggregate retrieval time of the repo dates, with any
per-entry retrieval named in its `note`),
`categories` (ordered `id`/`label` pairs) and `sites`, where each entry is:

| field        | meaning                                                         |
|--------------|-----------------------------------------------------------------|
| `name`       | original repository name (slug, shown in the details card)     |
| `title`      | hand-written display title                                       |
| `category`   | primary category `id`                                            |
| `alsoIn`     | optional list of extra category `id`s the card is also shown in  |
| `url`        | GitHub Pages URL                                                 |
| `repository` | GitHub repository URL                                            |
| `screenshot` | relative path, `assets/previews/<name>.webp` (name lowercased)   |
| `screenshotCapturedOn` | date (`YYYY-MM-DD`) this entry's preview was captured (received, if `screenshotDateKind` is `received`) |
| `screenshotDateKind` | optional; `received` only for a user-supplied screenshot (now just `yt2tab`): the date above is when it was received and the actual capture date is unknown |
| `createdAt`  | GitHub repository `created_at` (ISO 8601 UTC), repo metadata     |
| `updatedAt`  | GitHub repository `updated_at` (ISO 8601 UTC), repo metadata     |

A site with `alsoIn` keeps its primary `category` and gets an extra card in each
listed section; its card label names the primary category first. Category checkboxes and
section headers count every member, while the empty state counts unique sites. Currently every Art & 3D site is also in
Personal & Portfolio, and `aleph-quest` and `scribes-labyrinth` are also in Faith & Bible Study.

Display titles were written by hand, using the 2026-10-18, 2026-10-19, 2026-10-20, 2026-10-21, 2026-10-28, 2026-10-30 and 2026-11-06 scans' page
titles and headings only as hints. Scraped page text is never stored or rendered; the repo slug
in the details card tells apart pages with similar titles (e.g. the three Tetris builds
and the personal-site versions).

## Updating the inventory

Edit `data/sites.json`, add or replace the matching preview in `assets/previews/`,
set that entry's `screenshotCapturedOn`, update the snapshot date in `data/sites.json`,
`index.html` and this README, and set the new entry's `createdAt` / `updatedAt` from the
GitHub API. Advance `repositoryDates.retrievedAt` only when every entry's dates are refreshed
from that retrieval; otherwise leave it and name the entry's own retrieval time in
`repositoryDates.note` and this README. Reconcile the owner Pages inventory and keep the curated
listed/deferred counts true, then adjust `EXPECTED_COUNT`, `EXPECTED_CATEGORIES`,
`EXPECTED_ALSO_IN`, `EXPECTED_SITES` (including capture dates), `DATES_RETRIEVED`,
`GUITAR_RETRIEVED`, `ALEPH_RETRIEVED`, `BAKING_RETRIEVED`, `SCRIBES_RETRIEVED`, `NEURAL_RETRIEVED` and `DEFERRED` in `tests/verify.mjs`.

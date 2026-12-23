# Tay Labs — Group Website

Single-page research group website for the Tay Lab (Roland Yingjie Tay, NTU). The canonical source of truth is the Claude Design project **"Group Website"** (file `Tay Labs.html`) at https://claude.ai/artifact/BZUgwMjpXSPpHo5krmNd4D (the old `claude.ai/design/p/019de2b0-…` link redirects there). The repo serves the synced copy as **`index.html`**.

## Deployment & sync
- **Source of truth:** the Claude Design project above. Roland edits the site there.
- Sync is on demand: Roland types **`/design-site-sync`** in Claude Code. It reads the design artifact's files, updates `index.html` + any new `assets/`, commits, pushes to `origin main`, and checks the live site. The old scheduled task of the same name is off.
- Push to `main` on https://github.com/rola0002-blip/tay-labs auto-deploys via Vercel (project **"tay-labs"**). Primary URL: **https://taylabs.org** (custom domain; www.taylabs.org 308-redirects to the apex); https://tay-labs.vercel.app remains as an alias.
- DNS is on Cloudflare (zone **taylabs.org**): `@` and `www` are both `CNAME → de76cb36890dfca0.vercel-dns-017.com`, **DNS only / grey cloud** — never switch them to proxied (causes redirect loops).
- Manual edits to `index.html` will be overwritten by the next sync — make content edits in Claude Design instead. Local uncommitted changes cause the sync to stop and report rather than overwrite.

## Aesthetic / system
- Industrial / SpaceX-Palantir feel: near-black background, off-white text, **single amber accent** (`oklch(0.78 0.14 60)`).
- Type: serif display + JetBrains Mono for eyebrows/labels. Uppercase mono for section numbering and meta text.
- Hairline 1px borders (`var(--line)`), generous whitespace, no rounded corners on layout containers, no gradients beyond subtle image masks.
- Center dot `·` (NOT hyphen) separates role tokens for people: `Energy Storage · Electrocatalysis`.

## Section order
1. Hero — HRTEM image, mission tagline, EST 2023
2. Mission / About — stats (people, papers, citations, h-index)
3. Research areas
4. Selected publications — defaults to **Highlights** filter (papers where Tay or current group members are first authors)
5. People — Postdocs / PhDs / Alumni. Postdocs and PhDs both use the `cols-6` grid (matching card/photo size); alumni render text-only.
6. News — 6 most recent + archive modal
7. Join us
8. Footer

## Data lives in JS arrays at the bottom of the file
- `pubs` — publications. `highlight: true` flags first-author-led papers for the Highlights filter.
- `postdocs`, `phds`, `alumni` — people. Alumni render as a text-only list (no portraits).
- `newsItems` — news/updates. Optional `photos: [...]` array opens a lightbox. Auto-sorted newest-first; top 6 on homepage, rest in the archive modal.

## Photo conventions
- Portraits: `assets/<name-slug>.jpg`
- News photos: `assets/news/<event-slug>.jpg`
- News card cover uses `background-size: contain` on black so journal TOC images aren't cropped.

## Editing rules of thumb
- New publication → prepend to `pubs`. Add `highlight: true` only if first author is Tay or a current group member.
- New news item → prepend to `newsItems`. Use date format `"YYYY.MM.DD"`.
- News items: refer to people by **full name** ("Wenwen Liu", "Roland Yingjie Tay") — never abbreviated last-name-initial form ("Liu, W.") or first-name-only ("Roland").
- Group multiple welcomes/awards into ONE news card with a `<ul class="news-list">` rather than separate cards.
- In the new-members `news-list`, wrap the **institution / affiliation** in amber for the most recent additions: `<span style='color:var(--accent)'>School of EEE</span>`. Use single quotes inside the JS string. The name stays default color.
- People role separators: ` · ` (space, middle dot, space) — never ` - `.
- Don't bold "Tay, R. Y." in author lists.

## Things to ask before changing
- Adding new sections / pages
- Changing the accent color or type system
- Reordering people sections (current order: Postdocs → PhDs → Alumni)

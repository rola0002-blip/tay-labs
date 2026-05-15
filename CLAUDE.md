# Tay Labs — Group Website

Single-page research group website for the Tay Lab (Roland Yingjie Tay, NTU). One file: **`Tay Labs.html`**.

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

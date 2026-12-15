# darkhorseftc.github.io

Website for Meridian Creek Middle School Robotics (FTC 33477 Dark Horse and 33744 MechaMustang) — custom Jekyll theme, built natively by
GitHub Pages on every push to `main`. Live at https://darkhorseftc.github.io

## Coach's guide

**Add a blog post:** create `_posts/YYYY-MM-DD-short-title.md`:

```markdown
---
title: "League Meet 0 recap"
---

Markdown body here.
```

**Add a portfolio entry:** same idea in `_portfolio/` (see the template entry there).

**Change the contact email:** one line in `_config.yml` (`email:`) — every
mailto button on the site follows it.

**Images:** drop files in `assets/img/`, reference as `/assets/img/name.jpg`.

## Hidden until ready

`/blog/` and `/portfolio/` render but are not linked from the homepage nav.
To go public with them, add to `_includes/nav.html`:

```html
<li><a href="/blog/">Log</a></li>
<li><a href="/portfolio/">Portfolio</a></li>
```

## Structure

- `index.html` — the single-page homepage (hero, season, schedule, team, sponsors)
  - **Schedule:** one `.sched-row` per event, in date order, each with `data-start` and `data-end` (YYYY-MM-DD), `data-name`, and an optional `data-where`. A script at the foot of the page dims events that are over, flags the next one, and names it in the top bar, so the page stays current on its own. An event counts as over when its last day has passed, when its `data-until` time (HH:MM, 24-hour) has passed on that day, or when the row carries `data-over`. To change the schedule, edit the rows; nothing else needs touching.
  - **Sponsors:** the levels and what each receives match the sponsor packet. The **Sponsor packet (PDF)** button opens `assets/docs/mcms-robotics-sponsor-packet.pdf`: the two-page packet from the team app, without the school district's W-9 and without a phone number (in the app, `/sponsors/packet.pdf?web=1`). Post only that copy: the packet the app prints for handing out carries a coach's phone number, which must not go on the website or into this repository. The file is a snapshot. Page 1 names the next two home meets and page 2 gives a gift date for the sponsor board, so replace the file after each home meet. Keep the file name, so links to it keep working.
- `_includes/` — topbar, nav, footer, head shared by every page
- `_layouts/` — `shell` (page frame), `post`, `portfolio-entry`
- `assets/css/main.css` — the whole theme: blue grounds, honey ink, Fredoka + Jost (both SIL OFL, self-hosted in `assets/fonts/`)

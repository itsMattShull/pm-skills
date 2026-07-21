# PM Skills Matrix & Self-Assessment

A self-contained web app for training product managers on the skills expected at each seniority level, with a self-assessment tool to track how those skills develop over time.

Open `pm-skills-training.html` in a browser (or visit the GitHub Pages URL once this repo has it enabled) — no build step, no server-side code, no dependencies.

## What it does

- **Skill matrix** — 64 skills grouped into 7 categories, shown against 5 seniority levels (Associate PM → Director of Product Management). Marks are cumulative: a solid mark is where a skill becomes core focus, a lighter mark means it's still expected at a higher level.
- **Skill detail pages** — click any skill for its description, a worked example, and curated learning resources (articles and podcast episodes), each linking out to the original source.
- **Self-assessment** — click "Take Assessment," pick your role, and rate your comfort 1–5 on every skill expected at that level (plus optional "stretch" skills from the next level up). Results are saved locally with a timestamp.
- **Assessment history** — "View Assessments" shows a table of every skill you've rated across all your past assessments, with trend arrows against your previous score, plus Export/Import buttons to back up or move your history between browsers.

## Files

| File | What it is |
|---|---|
| `pm-skills-training.html` | The app: all HTML/CSS/JS, no external libraries. Fetches `data.json` on load. |
| `data.json` | All skill data — matrix, categories, descriptions, examples, and resources. Edit this to add or change content; no need to touch the HTML. |
| `.claude/launch.json` | Local dev server config (`python3 -m http.server`), used for testing — not needed for GitHub Pages. |

## Editing skills or resources

Open `data.json` directly:

- **`levels`** — the 5 seniority levels, in order.
- **`categories`** — the 7 skill groupings; each lists the skill slugs it contains, in display order.
- **`matrix`** — keyed by skill *name* (not slug), one boolean per level, in the same order as `levels`. Cumulative — once `true`, later levels should stay `true`.
- **`skills`** — keyed by slug. Each has `name`, `category`, `description`, `example`, `sections` (resource groupings), `resources` (each resource has `sectionId`, `title`, `liveUrl`, `archivedUrl`, `author`, `jobTitle`, `company`, `summary`), and `relatedSkills`.

To add a resource to an existing skill, add an entry to its `resources` array with a matching `sectionId`. To add a brand-new skill, add an entry to `skills`, list its slug under the right category in `categories`, and add its level row to `matrix` keyed by its `name`.

The app reads all of this dynamically — no code changes are needed for new skills or resources to show up in the matrix, the skill detail page, or the self-assessment flow.

## Data sources

- The original 44 skills, their level matrix, and their article resources were recovered from **Practica** (formerly BestPracticer), a product-management training site that's now offline, via a public Wayback Machine archive.
- Podcast episode resources come from the **[Lenny's Podcast Transcripts](https://github.com/ChatPRD/lennys-podcast-transcripts)** repo, ranked by YouTube view count per topic.
- 20 additional skills (e.g. OKRs, Decision Making, Product Led Growth) were added based on gaps found against that same podcast index. Unlike the original 44, there's no sourced leveling data for these — their level placement in the matrix is a judgment call, not derived from a real company framework.

## Known limitations

- **Assessment history is local to one browser.** It's stored in `localStorage`, tied to the exact URL/origin you're viewing the app from. Switching browsers, devices, or using a private window means starting fresh — use Export/Import to move history around.
- **Some external resource links may age out.** Where available, a resource card includes an "(archived copy)" fallback link to a Wayback Machine snapshot.
- **A few podcast episode entries have corrected author names.** The source repo has some mislabeled guest fields (e.g. a transcript filed under one guest's name but actually about someone else); these were corrected by checking against the actual title/description before being added here.

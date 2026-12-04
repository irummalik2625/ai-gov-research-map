# AI in Government Research Map

An open, interactive map of the latest research on AI and LLMs in the public sector. Studies are tagged by theme, region and publication date, and linked by how they build on or challenge each other.

**See the map:** https://irummalik2625.github.io/ai-gov-research-map/

Maintained by Irum Malik.

## What's on the map

- **Map:** every study as a dot, grouped into nine themes, with lines showing which studies build on or challenge each other.
- **Threads:** six big lessons for people who run public services, each with a practical "what to do".
- **Inventory:** a searchable table of every study, with charts by quarter and by region.

## Suggest a study

Read a study that isn't on the map? There are three ways to add it:

1. **The suggestion form** on the map page (no account needed). Each suggestion is checked before it appears.
2. **A GitHub issue** using the [Suggest a study](../../issues/new?template=suggest-study.yml) form.
3. **A pull request** that edits `data/studies.json` (and `data/links.json` if you want to connect it to other studies).

## How the data is organised

| File | What it holds |
|---|---|
| `data/studies.json` | One entry per study: title, authors, link, publication month, region, theme, type and a one-line finding |
| `data/links.json` | Connections between studies: `builds` or `challenges`, with a short note |
| `data/threads.json` | The cross-cutting threads and the studies in each |
| `data/themes.json` | The nine themes |
| `data/config.json` | The suggestion form link and the Google Sheet (shared as view-only) that holds suggestions |

Approved suggestions from the Google Form are read straight from its response sheet: any row marked `yes` in the **Approved** column appears on the map, labelled as community-suggested.

## Notes on the evidence

Findings are summarised in plain language; follow each link for methods and caveats. Vendor-commissioned surveys are marked, and dates given only as a year are approximate.

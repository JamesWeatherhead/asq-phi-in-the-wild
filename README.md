# ASQ-PHI — In the Wild

A calm, source-linked map of research and software reuse of ASQ-PHI.

**[Explore the map](https://jamesweatherhead.github.io/asq-phi-in-the-wild/)** · [Dated research impact log](RESEARCH-IMPACT.md) · [Evidence and methodology](https://jamesweatherhead.github.io/asq-phi-in-the-wild/audit-report.html)

The December 17, 2026 check documents **29 external reuse projects** across 24 evaluations or corpus analyses, four software integrations and one methodological adaptation. [LocalScrub](https://jamesweatherhead.github.io/asq-phi-in-the-wild/#project/localscrub) is the newest evaluation, up from 28 projects on December 11. Nine reference-only records are available in the Projects directory under Mentions. Related papers, repositories, releases and model cards count once per project.

Six independent papers or preprints cite the ASQ-PHI article, and five used the dataset. A University of Zurich course report also cites the article and evaluates the dataset. The [impact log](RESEARCH-IMPACT.md#december-17-2026) and [cross-platform search report](audit-notes/2026-11-29-deep-search.md) link the primary evidence.

Select a station for its project and sources. Hover or keyboard focus reveals its documented date and reference. Select the ASQ-PHI origin for the original paper, repository and dataset. On phones, the map becomes a taller, scrollable composition with readable names and 44-pixel station targets.

## Original work

Weatherhead, Golovko & McCaffrey. *Data in Brief* (2026).

- [Peer-reviewed paper · 10.1016/j.dib.2026.112586](https://doi.org/10.1016/j.dib.2026.112586)
- [ASQ-PHI repository](https://github.com/JamesWeatherhead/asq-phi)
- [Dataset v1 · 10.17632/csz5dzp7nx.1](https://doi.org/10.17632/csz5dzp7nx.1)

## Reading the map

Routes group **evaluation**, **integration**, and **methodological adaptation**. Their joins do not establish collaboration or dependence between projects. Stations proceed from earlier to later documented dates along each route; the map is not a shared calendar scale.

Dates refer to the cited submission, commit, release or page update. They do not necessarily establish the first use of ASQ-PHI. Records with only a month or no source date stay outside the dated cumulative History view. Verification establishes a supported relationship; performance results have not been independently rerun. The evidence report records methods, scoring differences, publication status, search limits and caveats.

## Update the record

Record each dated check and its changes in [RESEARCH-IMPACT.md](RESEARCH-IMPACT.md). Edit [`data/adoptions.json`](data/adoptions.json) for verified external project evidence. Keep one record per related project family, with primary sources, an evidence locator, date basis, review date, methodology and caveats. Never assign a date from the order in which a project was discovered.

- `verified` means primary evidence supports the classified relationship.
- `external` excludes creator-owned work.
- `countedAsReuse` excludes citation or mention alone.
- `date`, `dateLabel`, and `dateSourceUrl` document the evidence date; use `null` when the day is unknown and `dateMonth` (YYYY-MM) when the source gives a month.
- `display` and `hover` hold concise labels; `origin` holds original-work metadata.
- `auditDate` is the audit cutoff. Change a record's `verifiedAt` only after reviewing its sources again.

Counts, filters, project panels, History and the report derive from the JSON. The SVG route composition lives in `theme-transit.js`; review label spacing and route geometry when adding stations.

Rebuild and check after edits:

```sh
python3 scripts/build-report.py
python3 scripts/validate.py
node scripts/verify-map.mjs
node --check app.js
node --check art.js
```

Preview locally from this directory:

```sh
python3 -m http.server 8765
```

Open `http://localhost:8765/`. Project links use `#project/<id>`.

## Publishing

GitHub Pages serves `main` from the repository root. A push to `main` triggers the Pages build. Relative assets and `.nojekyll` support the repository site path. No build framework, runtime package installation, external fonts, analytics or CDN dependencies are required. When changing code or styles, update the asset version in the HTML and module imports so returning visitors receive the new files; evidence JSON is fetched without browser caching.

To suggest a documented use or correction, [open an issue](https://github.com/JamesWeatherhead/asq-phi-in-the-wild/issues/new) with the project name and primary evidence URL.

## Audit scope and rights

The map reflects a bounded public-source audit through December 17, 2026. The dated log records search coverage and outstanding leads for each check. Sources may change after review. The map reports each project's published results and scoring method. The reviewers did not rerun the benchmarks.

The website code is MIT licensed. Linked papers, datasets, software, project names and attributed evidence excerpts retain their respective rights and licenses. This record does not imply endorsement by the listed projects.

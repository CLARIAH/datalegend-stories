# dataLegend data stories

Source of <https://stories.datalegend.net>: the gallery of dataLegend data
stories on economic and social history, by the International Institute of
Social History (IISG), its students and the projects it hosted.

Data stories combine a narrative with live queries on Linked Data. From 2018
they ran on Druid, dataLegend's triplestore, at druid.datalegend.net. At the
end of 2026 Druid moved from TriplyDB to LDMax; the stories and their live
queries only worked on TriplyDB. This site keeps them:

- **Druid stories:** PDF snapshots taken in December 2026 (`pdf/`), also preserved in
  DataverseNL: [doi:10.34894/ULI7VP](https://doi.org/10.34894/ULI7VP).
- **Stories preserved in full,** with their data and rerunnable queries, in
  their own repositories:
  [datalegend-strikes](https://github.com/CLARIAH/datalegend-strikes),
  [datalegend-labourconflicts](https://github.com/CLARIAH/datalegend-labourconflicts) and
  [datalegend-deaths-1910-1920](https://github.com/CLARIAH/datalegend-deaths-1910-1920).
- **First-generation stories (2018-2021)** from the CLARIAH project in which
  data stories were developed: the original pages are kept as they were in
  the story folders (`catasto/`, `iisg/`, `replication_map/` and so on). Their
  live queries no longer run; a notice on each page says so. Where a later
  story has the same or a similar name, the old address forwards to it.

## History

This repository continues
[CLARIAH/wp4-stories](https://github.com/CLARIAH/wp4-stories), the
first-generation site, which stays as it was. Its full history is included
here.

## Building

A Quarto website, set up like [datalegend.net](https://github.com/CLARIAH/datalegend.net).
GitHub Actions renders it and publishes it to GitHub Pages on every push to
`main`. To preview locally:

```bash
quarto preview
```

The gallery (`index.qmd`, `pdf/`, `thumbs/`) is generated from the Druid
export, which is not public.

## Rights

The stories remain the work of their authors, and images in them remain with
their sources.

# Search documentation — ML experiment provenance systematic review

The systematic database search was closed on **16 February 2026**. The following search strings and record counts describe the **primary database search** and correspond to the four BibTeX export ZIP files in this repository.

## ACM Digital Library

Search strategy:

`(provenance OR "provenance tracking") AND ("machine learning" OR "deep learning" OR "data science") AND (workflow* OR pipeline* OR experiment* OR tracking OR system* OR script* OR analys*)`

Records exported (before deduplication): **226**.

## IEEE Xplore

Search strategy:

`(("provenance" OR "provenance tracking") AND ("machine learning") AND (workflow* OR tracking OR system*))`

Records exported (before deduplication): **234**. The original export is split across three BibTeX files in `ieee.zip`.

## ScienceDirect

Search strategy:

`("provenance" OR "lineage") AND ("machine learning" OR "deep learning") AND ("training" OR "hyperparameter" OR "evaluation" OR "preprocessing" OR "pipelines")`

Records exported (before deduplication): **148**. The original export is split across two BibTeX files in `sciencedirect.zip`.

## SpringerLink

Search strategy:

`("provenance" OR "provenance management") AND ("machine learning") AND (system* OR platform* OR software OR management)`

Records exported (before deduplication): **3**.

## Selection summary

- Primary database records: **611**.
- Duplicates removed: **4**.
- Unique records screened: **607**.
- Excluded at title/metadata stage: **567**.
- Reports sought for retrieval: **40**.
- Reports not retrieved: **0**.
- Reports assessed at full text: **40**.
- Full-text reports excluded: **5** (manuscript target; previously documented reasons cover only three reports: no eligible structured lineage: 1; non-primary vision/position: 2).
- Eligible primary-search reports: **35** (manuscript target).
- Additional eligible reports identified through reference checking and publication-family tracing: **8** (manuscript target; identification routes pending verification).
- **Final corpus: 43 primary reports describing 29 system families.**

**Draft pending author verification:** These revised counts are manuscript targets, not independently verified screening outcomes. The previous exclusion breakdown documents one report lacking eligible structured provenance and two non-primary vision/position reports; it accounts for only three of the five target exclusions. Records ID 333 and ID 610 were previously awaiting full-text verification. Their final eligibility decisions and the reasons for the two remaining exclusions require confirmation; no reasons are assigned here. The identification routes for the eight additional reports also require verification before publication.

## Supplementary coverage

Scopus was used separately as a supplementary check; no additional eligible primary study was reported from this check. No Scopus export is supplied, and Scopus records are not part of the 611-record primary search stream. In addition to the database-search stream, reference checking and publication-family tracing were used to identify additional relevant publications, including studies not retrieved through the database searches and publications describing extensions, demonstrations, or applications of identified provenance systems. All additional publications were assessed using the same inclusion and exclusion criteria as database-search reports. Publications describing the same technical lineage were consolidated under one system family. The revised manuscript target of eight additional eligible reports is counted separately from the primary database records, pending verification of their identification routes.

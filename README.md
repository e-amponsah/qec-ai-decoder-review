# Data: AI decoders for topological quantum error correction, a systematic evidence audit

This repository holds the data behind the systematic review
*Are AI decoders ready for fault-tolerant quantum computers? A systematic review and evidence audit of neural decoding for topological quantum error correction*.
It contains the search exports, screening records, full-text extraction and study coding from which every count,
figure and supplementary table in the article was derived.

## What the review found, in one paragraph

We reviewed 87 studies (93 reports) of machine-learning decoders for surface, toric, colour and related topological codes,
published up to 9 January 2026 (PRISMA 2020). We coded each study for how realistic its noise model is, how strong its classical
comparison decoder is, whether it decoded data from a real quantum processor, how decoding speed was measured, and whether it
was tested under drifting device noise. 28 studies use realistic noise, 11 of those also use a strong classical baseline,
7 of those decode real device data, and none tests a decoder under calibration drift.

## Contents

| Path                                                   | What it is                                                                                                                                                              |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `data/raw/search_exports/`                           | Search results as exported (RIS). Google Scholar (`gs.ris`, `gsnew.ris`) and Scopus (`scopus.ris`); searched 9 January 2026.                                     |
| `data/raw/covidence/`                                | Screening exports: records excluded on title and abstract (`irrelevant`), excluded at full text with reasons (`excluded`), and passed to extraction (`included`). |
| `data/extraction/SCHEMA.md`                          | Definitions of all extracted fields.                                                                                                                                    |
| `data/extraction/extraction.jsonl` (`.csv`)        | One record per report, with the page, table or figure supporting each value (`evidence`).                                                                             |
| `data/extraction/exclusions_at_extraction.csv`       | Reports excluded while extracting, with reasons.                                                                                                                        |
| `data/extraction/study_list.csv`                     | Study labels, years and titles.                                                                                                                                         |
| `data/extraction/verification_sample.csv`            | Random 10-study sample used to confirm extraction schema.                                                                                                              |
| `data/derived/study_coding.csv`                      | Evidence coding of the 87 studies used in every analysis.                                                                                                               |
| `data/derived/numbers.json`, `prisma_counts.json`  | Every count reported in the article, for all studies and excluding theses.                                                                                              |
| `data/supplementary/Supplementary_Tables_S1_S2.xlsx` | Supplementary Tables S1 and S2 of the article.                                                                                                                          |
| `references/included_studies.bib`                    | Bibliographic records of all included reports. `included_keys.csv` links each record ID used in the data files to its key.                                            |

Records are identified by their Covidence record ID throughout the data files. Full texts of the included studies are not
redistributed, for copyright reasons; each is identified in `references/included_studies.bib`.

## How to cite

Please cite the article and this dataset (see `CITATION.cff`; the Zenodo DOI is shown on the release page).

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). See `LICENSE`.

## Contact

Quantum Computing and Assistive Technologies Lab, Kwame Nkrumah University of Science and Technology, Kumasi, Ghana.
Corresponding author: Elliot Amponsah.

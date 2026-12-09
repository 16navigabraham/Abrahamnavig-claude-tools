# Verification notes

## What was verified, and how
- **12 journal articles** (all MDPI, open access) in `related_works.md`. For each: full text read on the publisher page (MDPI HTML reached via `doi.org`), and title, authors, journal, year, volume/issue/pages and DOI confirmed against Crossref (`api.crossref.org/works/<DOI>`).
- The two **dataset papers** (Sharafaldin et al., ICCST 2019 and ICISSP 2018) were confirmed against Crossref only (title, authors, DOI, pages). Their content was not read, and they are not counted among the reviewed studies.

## Limits of the reading
- Tables and figures were not machine-readable in the page text. Numbers quoted come from the abstract, running text or conclusion only. Where a per-model table would be needed (e.g. Alduailij et al., Ma et al.), the entry says so.
- Train/test split or k for cross-validation is written "not stated"/"not located" where I could not find it in the text; a figure caption or table may still contain it. Cases: Alduailij 2022 (not stated), Han 2024, More 2024, Bibers 2025 (hold-out ratio), Abu Al-Haija 2022 (k).
- The "Limitation" field only contains what the authors wrote (conclusion, limitations, future work). Items labelled "Reviewer note" are my own factual observations from the paper's text and should be checked against the paper before you rely on them.
- Year convention: Sensors 24(1) articles 127 and 155 were published online on 26/27 December 2023 but belong to volume 24, so they are cited as 2024 (APA uses the volume year).
- Possible internal inconsistencies in the source papers (not corrected, only flagged): Raza et al. 2024 (CNN accuracy 0.98 in Section 5.2.1 vs 0.96/0.93 in Section 5.3 and "maximum at 0.85" for other metrics); Ibrahim et al. 2025 (abstract vs conclusion on which model reaches 99.85% for mitigation).
- Journals are all MDPI because that is the publisher whose full text could be read from this environment (see below). The proposal would benefit from a few IEEE/Elsevier/Springer articles that you can read through your university library.

## Candidates that could not be verified or were dropped
| Candidate | Status | Reason |
|---|---|---|
| Journal of Big Data 2024, DOI 10.1186/s40537-024-00994-7 (Alsaffar, Nouri-Baygi, Zolbanin) | **Not used** | Crossref confirms it exists: "Shielding networks: enhancing intrusion detection with hybrid feature selection and stack ensemble learning", J Big Data 11(1):133. The Springer page (link.springer.com / journalofbigdata.springeropen.com) returned a JavaScript "Client Challenge" that depends on a host (`idp.springer.com`) this environment's network policy blocks, so I could not read it. I did not describe its content. (Same first author as the Algorithms 2024 paper that is included as [10].) |
| Int. J. Information Security 2023, DOI 10.1007/s10207-023-00718-7 | **Not used; candidate description does not match** | Crossref gives this DOI as "Effective network intrusion detection using stacking-based ensemble approach" (Ali, Haque, Durad, Usman, Mohsin, Mujlid, Maple), IJIS 22(6):1781-1798. It does not match the candidate's description (critique of CICIDS2017 / new dataset CIPMAIDS2023-1). Springer full text was blocked (same reason), so I could not check what the paper contains or find the paper the description refers to. |
| MDPI Applied Sciences 2025, 15(19), 10579 | **Used as [11], description corrected** | The paper is "Ensemble-IDS" (Bibers, Arreche, Alayed, Abdallah). It uses RoEduNet-SIMARGL2021 and CICIDS-2017, **not UNSW-NB15** as the candidate list said. |
| arXiv 2410.15597 (Bibers, Arreche, Abdallah) | **Dropped (preprint)** | Earlier version of the same work as [11] (same 14 methods and datasets per its abstract; this arXiv record has no journal reference and no DOI). Cite the journal version [11]. |
| arXiv 2501.14311 (Suvra, real-time DDoS) | **Dropped** | Preprint (7 pages); no journal version found; not read in full. |
| arXiv 2503.05477 (Shohan et al.) | **Dropped** | arXiv metadata says it is a Springer CCIS chapter (ANTIC 2023, vol. 2091, DOI 10.1007/978-3-031-64064-3_7), i.e. conference proceedings, not a journal. Not read. |
| arXiv 2303.06513 (Hamarshe, Ashqar, Hamarsheh) | **Dropped** | Crossref lists the published version as a Lecture Notes in Networks and Systems book chapter (10.1007/978-3-031-33743-7_51), not a journal. Not read. |
| arXiv 2110.14911 (Seifousadati et al.) | **Dropped** | Preprint; no journal reference in arXiv metadata and no journal version found in a limited Crossref title search. Not read. |
| arXiv 2205.06177 (Zoghi, Serpen) | **Dropped** | Same as above. Not read. |
| arXiv 2210.02678 (Fatima, Ali) | **Dropped** | Same as above. Not read. |

The arXiv candidates were checked only through their arXiv API metadata (title, authors, date, journal reference/DOI fields) and a few Crossref title searches. A journal version might exist that these searches missed, so ask your supervisor or library to check before citing them.

## Other MDPI/Springer papers read but not used
- Sadhwani et al. 2023, *Applied Sciences* 13(17):9937 (lightweight DDoS detection on ToN-IoT/BoT-IoT): skimmed (abstract, conclusion, key sentences) and not used because ensemble learning is not its focus (RF is one of five classifiers) and it does not use the requested datasets.
- Saha et al. 2022, *Sensors* 22(23):9144 (ensemble feature selection for DDoS) was found by Crossref search and only its abstract was read; not used.

## Network/environment limits
- Allowed hosts were used as listed. `link.springer.com` and `journalofbigdata.springeropen.com` answer with a bot challenge; `api.core.ac.uk` was refused by the proxy. I did not try to bypass these.
- `api.semanticscholar.org` was reachable but gives abstracts only, so it was not used as a source for any entry.

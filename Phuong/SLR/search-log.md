# Search log — Phương — ACM Digital Library

## Search details

- Source: ACM Digital Library (`dl.acm.org`), Advanced Search.
- Search fields and limits recorded in the supplied workbook: AllField; publication years 2018–2026.
- Search date recorded in `03_final_included_ACM_v2.xlsx`: 2026-12-10.
- Search method: four separate queries. These are the queries recorded in the workbook; they are not the full Boolean String A from the issue.

| Query | Exact query | Results reported |
|---|---|---:|
| Q1 | `"OWASP Benchmark" "SpotBugs" "precision"` | 14 |
| Q2 | `"static application security testing" "Find Security Bugs" "recall"` | 4 |
| Q3 | `"SAST" "FindSecBugs" "F1"` | 13 |
| Q4 | `"vulnerability detection" "Semgrep" "false positive"` | 74 |
| **Total** | 4 independent ACM queries | **105** |

The workbook does not break the 87 retained records out by query. Do not infer per-query unique counts from the query result totals.

The workbook records 18 duplicates among the four search result sets (105 − 87). It separately records a one-record overlap between snowball results and the primary search set.

## Snowballing

Seed: R001, *Comparison and Evaluation on Static Application Security Testing (SAST) Tools for Java* (DOI `10.1145/3611643.3616262`). The workbook records 7 backward-reference records and 24 forward-citation records (31 discovered; 1 duplicate with the primary set; 30 new records retained). The resulting screening set is 117 records (87 primary + 30 snowball).

The workbook does not preserve a count of titles/abstracts actually inspected for each direction. Add those counts if available; do not infer them from records retained.

## Screening and full text

- V1: 117 records; 11 INCLUDE and 106 EXCLUDE.
- Full text sought: 11 records.
- Full text unavailable: 1 (EC-A).
- Full text assessed: 10; 3 INCLUDE and 7 EXCLUDE.
- Final included set: R001, R003, R027.

The workbook had treated 2019 as earlier than the study cutoff, while the team's approved `team-synthesis/ie_criteria.md` sets IC-Y to 2018 or later. The four 2019 records remain EXCLUDE, but their first failing reasons were corrected in `02_after_screening_v1.csv`: R007 and R094 fail IC-P, R091 fails IC-P, and R093 fails IC-T. The V1 totals are unchanged.

## Reproducibility checks

The workbook records query totals and screening results, but does not document the three checks requested in the RBL instructions. Complete these before treating the log as fully verified.

| Check | Status |
|---|---|
| Compare exported record counts against ACM result counts | Query-level totals are recorded above; retain/export screenshots or notes if available. |
| Randomly verify five records against ACM metadata (title, year, DOI) | Not documented in the workbook; pending. |
| Repeat the same queries and compare counts | Not documented in the workbook; pending. |

## Provenance and limitations

This draft was transcribed from `03_final_included_ACM_v2.xlsx` in the project workspace. All ten full-text-assessed records now have a PDF in `papers/`; seven are excluded records and three are final INCLUDE records. R095's PDF (SSRN preprint) was obtained on 2026-12-15 through a browser. R107 is the one record marked EC-A in the workbook. Several excluded papers are represented by openly accessible author preprints rather than the final publisher version; verify against the version used in the workbook before relying on page-specific details.

| V2 record | Local PDF | Version/source note |
|---|---|---|
| R001 | `Li_2023_SAST-Tools.pdf` | Author-hosted university PDF |
| R003 | `Lavens_2022_Web-Scanners.pdf` | KU Leuven repository copy |
| R018 | `Esposito_2024_SAST-Comparison.pdf` | arXiv author preprint |
| R027 | `Xiong_2026_Sifting-Noise.pdf` | arXiv author preprint |
| R031 | `Bennin_2026_Multi-agent-Workflows.pdf` | Downloaded from the ACM Open Access eReader (CC BY 4.0); unrelated to Java/OWASP Benchmark scope based on the abstract and available full text |
| R040 | `Zhao_2026_Budget-Aware.pdf` | Author-hosted preprint |
| R051 | `Zhou_2026_Hybrid-Testing.pdf` | Preprints.org version; verify it against the final DOI version |
| R065 | `Liu_2023_Java-QA.pdf` | Author-hosted university PDF |
| R095 | `Altiero_2026_CWE-aware-Fusion.pdf` | SSRN submitted version (DOI `10.2139/ssrn.7113580`), the only legal OA copy listed by OpenAlex, Unpaywall and Semantic Scholar; the publisher version (Elsevier JSS, DOI `10.1016/j.jss.2026.113202`) is paywalled. Scripted download failed with a TLS reset; downloaded manually via browser on 2026-12-15. Full-text check confirms the V2 decision EXCLUDE — IC-P: OWASP Benchmark (Java 2,657 samples) is merged with CAPEC LLM, Juliet, CrossVul and CVEfixes into one Java benchmark and results are reported only per language/CWE family (Table 5 p.19; §6 pp.24–26). IC-I also not met: SpotBugs/FindSecBugs excluded because they need bytecode (§4.3 p.12; Table 6 p.20); Semgrep uses a broad set of rule packs, not `p/java` (§5.2 pp.20–21). Version caveat: preprint, not the final JSS version. |
| R098 | `Li_2026_Top-CWEs.pdf` | Author-hosted university PDF |
| R107 | Missing | Marked EC-A in the workbook; no full text was available during V2 screening |

The log records workbook values without claiming that undocumented validation steps were performed. Retain the workbook as the working source until the query counts and original ACM exports have been checked.

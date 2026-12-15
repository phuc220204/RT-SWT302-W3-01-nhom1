# PRISMA flow — Phương (ACM Digital Library)

Counts reconciled after running official **String A** (`AllField`, 2018–2026) on 2026-12-15 and verified against `01_all_records.csv`, `02_after_screening_v1.csv`, and `03_final_included.csv`.

| Stage | Primary ACM search | Snowball | Total |
|---|---:|---:|---:|
| Records identified before deduplication | 147 | 31 | 178 |
| Duplicate records removed | 0 | 2 | 2 |
| Records screened by title/abstract (V1) | 147 | 29 | 176 |
| Excluded at V1 | 137 | 27 | 164 |
| V1 INCLUDE; full text sought | 10 | 2 | 12 |
| Full text not retrieved (EC-A) | 0 | 1 | 1 |
| Full text assessed | 10 | 1 | 11 |
| Excluded after full-text assessment | 7 | 1 | 8 |
| Included in final synthesis | 3 | 0 | **3** |

Final included records: **R001, R003, and R027** (all from the primary ACM search).

- **Primary ACM search (String A, `AllField`, 2018–2026):** 147 unique records (0 internal duplicates), superseding the earlier 4 split queries (87/87 earlier ACM records are contained within the 147 String A results; 1 record `R098` previously in snowball now appears in primary ACM search; 59 new records `R118`–`R176` added, of which 1 record `R125` advanced to V2 and was excluded under `IC-P`).
- **Snowballing (seed R001):** 31 records identified (7 backward + 24 forward); 2 duplicates removed against the primary ACM set (1 prior overlap + `R098`) → 29 screened at V1; 2 advanced to full text (`R095` excluded `IC-P`, `R107` not retrieved `EC-A`).
- **Reconciliation check:** Every row satisfies `Primary ACM search + Snowball = Total`, `147 − 137 = 10` (ACM V1 INCLUDE), `29 − 27 = 2` (Snowball V1 INCLUDE), and `3 included + 8 full-text excluded + 1 EC-A = 12 V1 INCLUDE`.

## Search breakdown (2026-12-15)

| Step | Fields | Date filter | ACM results | Role |
|---|---|---|---:|---|
| String A (3 blocks) | Title / Abstract / Keywords | 2018–2026 | 0 | `< 20`: dropped Block 3 per protocol |
| String A without Block 3 (2 blocks) | Title / Abstract / Keywords | 2018–2026 | 4 | Still `< 20`; missed all 3 core Java/OWASP papers |
| **String A (3 blocks, selected)** | **`AllField` (Anywhere)** | **2018–2026** | **147** | **Within 20–500; used in PRISMA above (Run 2 repeat: 147)** |

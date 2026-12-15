# RQ check — Phương — ACM Digital Library

Project RQ: On OWASP Benchmark v1.2 (Java), how does SpotBugs with Find Security Bugs compare with Semgrep using the `p/java` ruleset on precision, recall, and F1?

The checks below use the full-text decisions and notes recorded in the supplied workbook. “Not reported” means the workbook does not establish the item; it is not evidence that the paper never reports it.

| Record | P: OWASP Benchmark v1.2 / Java | I: SpotBugs + FindSecBugs | C: Semgrep `p/java` | O: P, R, F1 | RQ assessment |
|---|---|---|---|---|---|
| R001 | Yes; workbook notes 2,740 cases | Yes; SpotBugs 4.7.0 + FindSecBugs 1.12.0 | Semgrep 0.108.0 is included; the rule pack is not recorded | F1 values recorded: 82.8% for SpotBugs + FindSecBugs and 79.8% for Semgrep. Exact P/R values are not transcribed in the workbook. | Closest direct comparison (4/4 dimensions, with the rule-pack and exact P/R details unresolved). |
| R003 | Yes; workbook notes OWASP Benchmark v1.2 | Yes; SpotBugs 4.1.4 + FindSecBugs 1.10.1 | No Semgrep reported | TPR/recall and FPR are reported as chart values; no P/R/F1 triplet recorded | Partial counter-evidence for I and P/O; it does not compare the target pair. |
| R027 | Yes; workbook records OWASP Benchmark v1.2 | The workbook does not identify SpotBugs + FindSecBugs as the measured tool pair | Semgrep 1.145.0, default rules, is recorded; not `p/java` | P 56.3%, R 90.4%, F1 69.4%, FPR 74.8% (workbook, Table 2, p. 11) | Adjacent evidence on Semgrep and OWASP Benchmark; not a direct comparison of both target tools. |

## Check result

- R001 directly compares the two tool families on OWASP Benchmark, so the broad claim “no paper compares them” is not supported by this set.
- The workbook does not document Semgrep `p/java` for the included studies. R001's exact rule pack remains to be checked in the PDF.
- The supplied workbook does not provide exact precision and recall values for R001, or a paired per-case significance test across the target tools.
- R003 and R027 are relevant adjacent studies but do not replace a direct, fully specified comparison of the two target configurations.

Verify the extracted PDF details and page references before using this as a final evidence statement.

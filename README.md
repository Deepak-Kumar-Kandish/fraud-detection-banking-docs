# FraudGuard Documentation and Verified Evidence

This documents-only repository contains the implementation-aligned project report, revised modular chapters, UML designs, architecture/ML figures, and current UI screenshots for **FraudGuard — Fraud Detection in Banking Data by Machine Learning Techniques**.

Generated and verified on **11 December 2026**. The 80 files under `docs/` are byte-for-byte copies of the audited application documentation tree.

## Start here

- [Consolidated PDF report](docs/FraudGuard_Project_Report.pdf) — 65 pages, vector diagrams, landscape sequence sheets
- [Editable consolidated DOCX](docs/FraudGuard_Project_Report.docx)
- [Self-contained HTML report](docs/FraudGuard_Project_Report.html)
- [Markdown report](docs/FraudGuard_Project_Report.md)
- [Documentation correction log](docs/DOCUMENTATION_CHANGELOG.md)
- [Modular documentation index](docs/revised/README.md)
- [Verified model metrics](docs/model_metrics.json)

## Package contents

| Directory | Files | Contents |
| --- | ---: | --- |
| `docs/` root | 6 | Consolidated PDF, DOCX, HTML, Markdown, change log, and metrics JSON |
| `docs/revised/` | 21 | 19 generated modular DOCX chapters, retained organization profile, and index |
| `docs/uml/` | 27 | Nine UML diagrams in editable SVG, high-resolution PNG, and JPG |
| `docs/figures/` | 10 | Architecture, ML pipeline, comparison charts, confusion matrices, and dataset profile |
| `docs/screenshots/` | 16 | Current desktop/mobile Chromium workflow captures |
| **Total** | **80** | **25,651,849 bytes before Git compression** |

## Verification baseline

- AdaBoost selected on the supplied 5,736-row holdout: **99.7541% fraud F1**, **99.5706% recall**, **99.9368% ROC-AUC**
- Reference CSV SHA-256: `f6a1735df7e7d243b2b77f976cf3e6394cef333ed87c951c53420e028c820f72`
- Application verification: **23/23 tests**, **991/1,091 statements = 90.83% coverage**, clean Ruff/Django/deployment checks, verified isolated lockfile closure, and zero browser console errors
- All 21 DOCX archives validated; PDF checked for 65 non-empty pages and zero out-of-bounds text blocks
- Google Drive copy verified across all 80 names and byte counts; PDF and DOCX text extraction succeeded

## Integrity check

```bash
sha256sum -c MANIFEST.sha256
```

## Scope and exclusions

This is academic decision-support documentation, not a certified banking control. Holdout metrics apply only to the supplied synthetic-style dataset and require external validation before operational use.

The full reference CSV, synthetic source CSV, databases, SQL dumps, `.env` files, passwords, uploaded customer files, and joblib/pickle artifacts are intentionally excluded. `docs/revised/ORGANIZATION PROFILE.docx` is retained unchanged for provenance; its organizational claims were not independently verified.

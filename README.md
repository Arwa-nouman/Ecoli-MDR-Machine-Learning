# E. coli MDR Genomics and Machine Learning

A research workflow integrating antimicrobial susceptibility phenotype data with AMRFinderPlus-derived genomic features, followed by exploratory association analysis and machine-learning classification.

## Repository status
**Research draft — not a validated or publication-ready release.** The notebook is cleaned of stored outputs and private execution metadata, but its full execution and scientific validation remain outstanding. Historical results are provisional.

## Repository contents
- `notebooks/Ecoli_MDR_Machine_Learning.ipynb` — working Colab workflow (outputs cleared; environment setup cells removed; destructive Drive cleanup cell excluded).
- `docs/methodology.md` — workflow and validation requirements.
- `requirements.txt` — core Python dependencies.
- `results/figures/`, `results/tables/` — reserved for verified, shareable outputs; currently empty.

## Workflow overview
1. Load phenotype metadata and accession/isolate mapping.
2. Associate isolate records with genome assemblies.
3. Run AMRFinderPlus against a documented database release.
4. Construct isolate-by-feature presence/absence data.
5. Integrate genomic features with phenotype data.
6. Define antimicrobial non-susceptibility and MDR labels using verified standards and antimicrobial categories.
7. Train and evaluate leakage-safe models; interpret only after validation.

## Data availability and responsible use
The source dataset is associated with the University of Liverpool Data Catalogue record [3008](https://datacat.liverpool.ac.uk/3008) and NCBI BioProject `PRJNA1297298`. Check the source record, associated publication, data licence, and any privacy/re-identification restrictions before redistributing any downloaded data or isolate-level results. This repository intentionally does **not** include genome assemblies, phenotype source files, accession mappings, isolate identifiers, or the AMRFinder database.

Do not commit large raw genome archives, local paths, credentials, private data, or database files.

## Reproducibility
Use Google Colab or a compatible Python environment. Install dependencies from `requirements.txt`. AMRFinderPlus is a separate command-line dependency; record its version and database release in any final report. Exact versions should be pinned after a successful clean run.

## Validation caveat
The current notebook contains exploratory/diagnostic code and previously encountered execution errors. The MDR category definitions, AST breakpoints, censored MIC handling, missingness, feature filtering and model evaluation require review. Do not quote previous accuracy/AUC/SHAP results as final findings.

## License
No code licence is assigned in this draft. Confirm rights to the original code and data before selecting a licence or publishing derived files.


## Results included in this release

- `results/figures/`: seven poster-oriented figures and a provenance note.
- `results/tables/`: compact summary CSVs for cohort/genomics, AST missingness, phenotype labels, split, model metrics, classification reports, Random Forest importance, and SHAP summaries.

**Important:** these summary CSVs were transcribed from the project preparation document. They are not the original full analysis tables or isolate-level data. The original Colab-generated full CSV files still need to be copied from Google Drive for a fully reproducible release. Figures are poster-oriented redraws, not necessarily original Colab exports.

## Scientific status

The reported model results are provisional. The notebook has not been fully re-executed and the MDR antimicrobial-category definition and AST breakpoint provenance require validation before publication. See `docs/methodology.md`.

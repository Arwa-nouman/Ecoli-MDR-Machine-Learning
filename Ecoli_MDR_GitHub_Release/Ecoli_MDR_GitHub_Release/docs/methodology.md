# Methodology and validation checklist

## Data integration
The intended cohort contains phenotype records for 736 isolates and an accession mapping table with 762 entries. The difference in cohort sizes and any unmatched isolate identifiers must be reconciled and documented before analysis. Do not assume a one-to-one match without checking uniqueness and missing matches.

## Genomic feature detection
Genome assemblies are analysed with AMRFinderPlus. Its output can include acquired resistance genes, point mutations and other AMR-associated features. Preserve feature type, symbol, sequence/context metadata where available. Build a binary isolate-by-feature matrix only after defining how duplicate calls and ambiguous calls are handled. Record AMRFinderPlus and database versions.

## Phenotype interpretation
Disk diffusion and MIC measurements are separate AST modalities. Apply the exact standard and edition used by the source study, with organism-specific breakpoints. MIC strings containing inequality signs are censored observations and must not be converted to exact numeric values without a defensible interval-aware rule. Missing and untested values are not susceptible results.

## MDR target
A commonly used MDR definition is acquired non-susceptibility to at least one agent in at least three antimicrobial categories. The antimicrobial category map must be validated against the selected definition and available tested agents. Avoid counting several agents from one category as separate categories. Define how intermediate results are treated and retain an indeterminate class when evidence is insufficient.

## Machine learning
Use only determinate labels for standard supervised classification unless another approach is justified. Split data before fitting preprocessing. Fit imputation, variance filtering, feature selection, scaling and resampling only within training folds (preferably through a scikit-learn Pipeline and cross-validation). Keep a final hold-out test set untouched until model selection is complete. Report class prevalence, confusion matrix, sensitivity/recall, specificity, balanced accuracy, ROC-AUC and PR-AUC with clear positive-class definition.

## Interpretation
Permutation importance and SHAP describe model behaviour, not biological causality. Recompute them after the corrected pipeline is frozen, and assess stability across folds or repeated splits.

## Release checklist
- [ ] Confirm source publication, data licence and redistribution permissions.
- [ ] Confirm AST standard, edition, breakpoint tables and antimicrobial category mapping.
- [ ] Reconcile 736 phenotype records with 762 mapping/genome entries.
- [ ] Validate MIC censoring and missing-data handling.
- [ ] Rebuild leakage-safe preprocessing and model evaluation.
- [ ] Re-run notebook from a fresh runtime with no errors.
- [ ] Add only verified, public-safe figures and aggregate tables.
- [ ] Pin exact software versions and add an appropriate code licence if authorised.

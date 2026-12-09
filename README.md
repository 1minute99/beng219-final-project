# Disentangling Cancer Type and Gene Expression in Drug Response Prediction

BENG 219 Final Project. We ask how much of a cancer cell line's drug response is explained by its cancer type, and
whether gene expression predicts response to the EGFR inhibitor **gefitinib** beyond what cancer type already explains.
The project links a molecular-scale measurement (gene expression) to a cellular-scale outcome (drug sensitivity) and
asks how much of that link sits at the tissue / cancer-type level.

| Notebook | Aim | Question | Main methods |
|---|---|---|---|
| [`Aim1.ipynb`](Aim1.ipynb) | **Aim 1** | How much of drug response is explained by cancer type? | Missing-value check, exploratory PCA of the drug-response matrix, label-only predictors (lineage / tissue / cancer type) for all 407 drugs scored by 5-fold CV, repeated with 5 seeds |
| [`Aim2.ipynb`](Aim2.ipynb) | **Aim 2** | Can gene expression predict response to gefitinib? | Training-mean baseline, EGFR only, cancer type only, ridge, LASSO, PCR and RBF-kernel SVR on the same 5 folds, hyperparameters tuned inside the training folds; feature stability, collinearity (VIF) and scale checks |
| [`Aim3.ipynb`](Aim3.ipynb) | **Aim 3** | Does gene expression improve prediction beyond cancer type? | Cancer-type mean + ridge on the residual, variance-based feature selection (Experiment 1), leave-one-tissue-out generalisation (Experiment 2), within-tissue permutation, paired bootstrap comparisons and fold-seed robustness (Experiment 3), MSigDB Hallmark pathway scores as features with a random-gene-set control and a pre-specified EMT test (Experiment 4) |

## Main results

- **Aim 1.** Cancer type explains about 18% of the response to a typical drug (median cross-validated R² over 407
  drugs, 0.175 ± 0.009 over 25 test folds); among solid tumours only, about 6%. PC1 of the response matrix (41% of
  variance) is general drug sensitivity, with blood cancers at the sensitive end.
- **Aim 2.** EGFR expression alone does not predict gefitinib response (ρ ≈ 0.01). Ridge on all 7,999 genes is the
  best model (R² = 0.268 ± 0.025, ρ = 0.51) and beats the cancer-type label (R² = 0.166) in all five folds.
- **Aim 3.** Expression adds to cancer type (ridge vs cancer type only: ΔRMSE +0.030, 95% bootstrap CI +0.016 to
  +0.044, 5/5 folds), but adding the cancer-type label to ridge adds nothing. Variance-based gene selection did not
  improve ridge. Models transfer to most unseen solid tissues, but not to blood cancers.
- **Aim 3, pathways.** 50 Hallmark pathway scores (R² = 0.162) did not beat cancer type alone (R² = 0.166), were
  clearly worse than ridge on all genes (ΔRMSE +0.032, CI +0.022 to +0.043, 5/5 folds), and did not beat random gene
  sets of the same sizes (p = 0.19). The pre-specified EMT score was associated with resistance even within cancer
  type (ρ = −0.14, p = 0.001 against random 193-gene sets).

## Repository layout

```
.
├── Aim1.ipynb                     # data overview + Aim 1
├── Aim2.ipynb                     # Aim 2 (gefitinib, expression models)
├── Aim3.ipynb                     # Aim 3 (expression beyond cancer type)
├── drug_response_labeled.csv      # data (see below)
├── cell_expression_labeled.csv    # data (see below)
├── h.all.v2023.1.Hs.symbols.gmt   # MSigDB Hallmark gene sets (Aim 3, Experiment 4)
└── README.md
```

Running the notebooks also creates `results/` (Aim 1 table read by Aim 2) and `report_outputs/` (Aim 3 tables and
figures).

## Data

| File | Content | Size |
|---|---|---|
| `drug_response_labeled.csv` | GDSC1/GDSC2 drug response, −log10(IC50) (higher = more sensitive), with labels `model_id`, `tissue`, `cancer_type`, `tissue_status` | 961 cell lines × 407 drugs (954 after removing the 7 non-cancerous lines; about 14% of values missing) |
| `cell_expression_labeled.csv` | Sanger Cell Model Passports RNA-seq expression, log-scaled, genes pre-filtered for variance ≥ 1, same labels | 806 cell lines × 7,999 genes |

801 cancer cell lines have both an expression profile and a gefitinib response; these are used in Aims 2 and 3.
We additionally derive `lineage` (*Hematologic* = tissue "Haematopoietic and Lymphoid", otherwise *Solid*), which is not
in the source data.

**Sources.**
- Drug response: Genomics of Drug Sensitivity in Cancer (GDSC), Wellcome Sanger Institute,
  <https://www.cancerrxgene.org/> (Yang et al., *Nucleic Acids Res.* 2013; Iorio et al., *Cell* 2016).
- Gene expression and cell-line annotations: Sanger Cell Model Passports, <https://cellmodelpassports.sanger.ac.uk/downloads>
  (van der Meer et al., *Nucleic Acids Res.* 2019).
- Pathway gene sets (`h.all.v2023.1.Hs.symbols.gmt`): MSigDB Hallmark collection v2023.1, gene symbols,
  <https://www.gsea-msigdb.org/gsea/msigdb/> (Liberzon et al., *Cell Systems* 2015), used in Aim 3, Experiment 4.
- The processed tables (cell lines × drugs and cell lines × genes) are those released with Abdel-Rehim et al. (2025),
  *Advancing Drug Development Through Strategic Cell Line and Compound Selection Using Drug Response Profiles*.
  Labels were added by matching each line's `model_id` (SIDM…) to the Cell Model Passports model annotations.

**Access terms.** All data are public and come from established, de-identified cancer cell lines. GDSC and Cell Model
Passports data are free for academic research under the terms on their websites. The Hallmark gene sets are used under the MSigDB
license terms.

**Where the files go.** The two CSVs are included next to the notebooks, which is where each notebook looks for them
first (it also checks one level up, and accepts `.bz2`-compressed copies). Alternatively, set `DATA_DIR` at the top of the setup cell. In Google Colab, all three notebooks
can download the CSV files from the team's Google Drive folder (requires access to that folder).

## Software

Tested with:

| Package | Version |
|---|---|
| Python | 3.9.6 |
| numpy | 2.0.2 |
| pandas | 2.3.3 |
| scipy | 1.13.1 |
| scikit-learn | 1.6.1 |
| matplotlib | 3.9.4 |
| jupyter (nbconvert / ipykernel) | 7.x / 6.x |

```bash
pip install numpy==2.0.2 pandas==2.3.3 scipy==1.13.1 scikit-learn==1.6.1 matplotlib==3.9.4 jupyter
```

## How to run

Run the notebooks **in this order**, each from top to bottom:

1. `Aim1.ipynb` — writes `results/aim1_r2_by_drug.csv`.
2. `Aim2.ipynb` — the final summary figure reads the Aim 1 table above; everything else is independent.
3. `Aim3.ipynb` — self-contained (reloads the data and re-creates the Aim 2 folds; section 7.1 reproduces Aim 2).
   Experiment 4 also reads `h.all.v2023.1.Hs.symbols.gmt` from the data folder.
   Tables and figures are also saved to `report_outputs/`.

From the command line:

```bash
jupyter nbconvert --to notebook --execute --inplace Aim1.ipynb Aim2.ipynb Aim3.ipynb
```

## Reproducibility and validation

- A fixed random seed (`SEED = 219`) is used for every fold split, model and permutation, so the numbers and figures
  are reproducible from the code.
- All models in Aims 2 and 3 are compared on the **same 5 outer folds**, stratified by tissue (tissues with < 10 lines
  pooled).
- Every fitted step (standardisation, PCA, gene selection, group means, hyperparameters) is fitted on the training
  folds only. Hyperparameters are chosen by an inner loop inside each outer training fold (leave-one-out for ridge,
  5-fold for LASSO and PCR, 3-fold for SVR), so test folds are never used for model selection.
- Uncertainty is reported as the spread across the 5 test folds, repeated CV with other seeds, paired fold-wise
  differences between models, and bootstrap confidence intervals (2,000 resamples of cell lines).
- "New data" means new cell lines from cancer types represented in training; leave-one-tissue-out (Aim 3, section 6.2)
  tests new tissues.

## Limitations

Cell lines only, from one dataset, with no external validation; IC50 can partly reflect growth rate or general drug
sensitivity; small tissues and cancer types give noisy per-group results; all gene–response associations are
correlational. See the end of each notebook for details.

# BENG 219 Final Project: Cancer Type and Gene Expression in Drug Response Prediction

Code for the white paper *Disentangling the Contributions of Cancer Type and Gene Expression to Drug Response
Prediction in Cancer Cell Lines*.

| Notebook | Content |
|---|---|
| `Aim1.ipynb` | Data overview; how much of drug response (407 drugs) is explained by cancer type; PCA |
| `Aim2.ipynb` | Gefitinib response from gene expression: baselines, ridge, LASSO, PCR, SVR |
| `Aim3.ipynb` | Expression beyond cancer type: feature selection, tissue generalisation, controls, Hallmark pathways |

## Data

All input files are in this repository, next to the notebooks.
- `model_list_20261013.csv`: Cell Model Passports source annotation file - Download list of all annotated models (931.57 kB)
- `cell_expression_1var.zip`: King group GitHub source Gene Expression data - 961 cell lines × 407 drugs
- `GDSC_1_2_non_redundant_drug_responses.csv`: King group GitHub source Drug Response data - 806 cell lines × 7,999 genes

Sources: processed tables from Abdel-Rehim et al. (2026, King group GitHub), derived from
[GDSC](https://www.cancerrxgene.org/) and [Cell Model Passports](https://cellmodelpassports.sanger.ac.uk/downloads);
labels (`tissue`, `cancer_type`, `tissue_status`) from the Cell Model Passports annotation file. Make sure to use the model list dated 20261013, also provided in case of update on the site

Use the Cell Line Labeling.ipynb to generate the labeled versions, also provided in this repository for convenience
- `drug_response_labeled.csv`: GDSC drug response, −log10(IC50), 961 cell lines × 407 drugs
- `cell_expression_labeled.csv`: Cell Model Passports RNA-seq expression, 806 cell lines × 7,999 genes
- `h.all.v2023.1.Hs.symbols.gmt`: MSigDB Hallmark gene sets v2023.1 (used in Aim 3), from
[MSigDB](https://www.gsea-msigdb.org/gsea/msigdb/).


## Requirements

Python 3.9.6, numpy 2.0.2, pandas 2.3.3, scipy 1.13.1, scikit-learn 1.6.1, matplotlib 3.9.4, jupyter.

## How to run

Run the notebooks in order, each from top to bottom: `Aim1.ipynb` → `Aim2.ipynb` → `Aim3.ipynb`.
`Aim2.ipynb` reads `results/aim1_r2_by_drug.csv` written by `Aim1.ipynb` for its final summary figure.
All results use a fixed random seed (`SEED = 219`); the full run takes about 6 minutes.

# Genetic Perturbation Response Prediction

**Author:** Iqra Amjad  
**Research areas:** Computational biology, functional genomics, machine learning

## Overview
Can machine learning improve predictions of average transcriptional responses to held-out combinations of genetic perturbations? This project evaluates residual learning against a biologically motivated additive baseline using public single-cell CRISPR activation data from K562 leukemia cells.

## Dataset
- 91,205 cells, 5,045 measured genes, 284 condition labels.
- 105 distinct single-target profiles and 131 unique double-target combinations.
- Original study: [Norman et al., Science (2019)](https://doi.org/10.1126/science.aax4438); [GEO GSE133344](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE133344).
- Actual processed file: [Norman H5AD](https://huggingface.co/datasets/kaichenxu/scCAFM-data/resolve/main/gene_perturbation_prediction/norman.h5ad), 218.66 MiB (reported as MB in notebook).
- SHA-256: `1feed9205895a0b108e1c47f1091f5c13b92a5b936b50b09d0c3afe333367501`.

## Methodology
1. Inspect experimental annotations and aggregate processed expression by condition in memory-efficient batches.
2. Pool alternative single-target labels using cell-count-weighted means; subtract the control profile to obtain individual responses A and B and observed combined response Y.
3. Construct additive prediction A+B and residual target R=Y-(A+B).
4. Build symmetric features from A+B, abs(A-B), and A*B.
5. Fit scaling and 20-component PCA within each training fold; train Ridge (alpha=10) and Random Forest (50 trees, maximum depth 5, minimum leaf size 3) to predict residuals.
6. Add predicted residuals to the additive baseline. Evaluate all 5,045 outputs with shuffled five-fold combination-level cross-validation (seed 42).

## Results
Pooled out-of-fold evaluation (lower MAE/RMSE is better; higher R² and correlations are better):

| Model | MAE | RMSE | R² | Mean Pearson | Mean Spearman |
|---|---:|---:|---:|---:|---:|
| No-change | 0.023400 | 0.087159 | -0.002764 | Undefined | Undefined |
| Additive | 0.013507 | 0.042250 | 0.764364 | 0.904872 | **0.492861** |
| Ridge | 0.012071 | **0.035718** | **0.831593** | 0.914546 | 0.454321 |
| Random Forest | **0.012050** | 0.036531 | 0.823839 | **0.917305** | 0.469142 |

Ridge reduced pooled RMSE by 15.46%; Random Forest by 13.54%. Both improved RMSE in all five folds and for 100/131 combinations each. The additive baseline retained the best mean rank correlation. In the highest observed non-additivity quartile, mean per-combination relative RMSE reductions were 21.15% and 19.79%, respectively.

## Biological interpretation
CEBPA+CEBPB and CEBPA+CEBPE exhibited the largest root mean square additive residuals (0.105444 and 0.101035). CEBP-associated combinations accounted for 8/10 highest-ranked pairs versus 21/131 overall. Gene-level residuals highlighted myeloid-associated genes (LST1, AIF1, TYROBP, CSF3R) and erythroid-associated genes (GYPA, GYPB, HBG2, HBZ). These are exploratory patterns, not validated enrichment, causal mechanisms or evidence of actual differentiation.

## Reproduce the analysis
1. Open `Genetic_Perturbation_Prediction.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Use a CPU runtime, install the documented dependencies and restart the session if required by Colab.
3. Run modules sequentially, authorize Drive access, and verify the dataset checksum above.
4. Inspect the generated `figures/` and `results/` directories under the project root in Drive.

The reported environment used Python 3.13.18; see `requirements.txt` for primary dependency versions. The notebook contains saved experimental outputs. A clean-runtime end-to-end rerun has not yet been independently verified. Do not commit the large H5AD dataset or private Drive content.

## Limitations
The effective sample size is 131 combinations, which can share genes. Evaluation tests held-out combinations, not necessarily unseen individual genes. The study is restricted to one cell line and condition-level averages. Upstream normalization and feature selection have not been independently verified; upstream leakage cannot be excluded. Hyperparameters are fixed, no external validation or formal significance testing was performed, and retrospective biological analyses are exploratory. Additivity is defined on the provided processed expression scale.

## Contribution
The project integrates established computational methods into a reproducible functional genomics workflow, including weighted aggregation, symmetric feature engineering, residual learning, held-out combination evaluation and biological interpretation. It does not claim a novel algorithm or previously unknown molecular interactions. AI assistance was used in developing code and documentation; the experiments were executed and reviewed in Colab by the author.

## References and tools
- [Original Norman study](https://doi.org/10.1126/science.aax4438)
- [Linear baseline benchmarking, Nature Methods (2025)](https://doi.org/10.1038/s41592-025-02772-6)
- [Scanpy](https://scanpy.readthedocs.io/), [AnnData](https://anndata.readthedocs.io/), [scikit-learn](https://scikit-learn.org/stable/), [NCBI Gene](https://www.ncbi.nlm.nih.gov/gene/)

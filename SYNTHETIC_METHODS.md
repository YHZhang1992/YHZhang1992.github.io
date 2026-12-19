# Synthetic methods library

39 methods · 20 runnable scripts · 13 public repositories

These small examples generate their own inputs and save results to a local `atlas_*` directory. Several methods share a script so their results can be compared on matched inputs. The method index below identifies the output for each question. Rerunning a script replaces the example outputs in its directory.

## Run one example

Use the **Script** link below to download a single raw file. Run it in a writable folder with the required packages installed. Alternatively, clone the corresponding repository and run the file from its root.

```sh
git clone https://github.com/YHZhang1992/Network-Analysis.git
cd Network-Analysis
python examples/atlas/reveal.py
```

This first example needs only Python 3.10 or later. It recovers a Boolean XOR relationship from a complete synthetic truth table. The individual inputs have zero pairwise correlation with the outcome.

## R setup

Tested with R 4.5.3 and Bioconductor 3.22 on Apple Silicon. The first lines of each script list its packages. To install the combined set in a fresh R library, run the following in R.

```r
install.packages(c("BiocManager", "coloc", "nlme", "lme4", "survival"))
BiocManager::install(c("WGCNA", "mixOmics", "variancePartition", "limma",
                       "edgeR", "GSVA"), ask = FALSE, update = FALSE)
```

Tested versions include coloc 5.2.3, WGCNA 1.74, mixOmics 6.34.0, variancePartition 1.40.2, limma 3.66.0, edgeR 4.8.2, GSVA 2.4.9, nlme 3.1-170, lme4 2.0-6 and survival 3.8-12. For a base R example, download [translation.R](https://github.com/YHZhang1992/Comprehensive-MoA-Exploration/blob/main/examples/atlas/translation.R) and run `Rscript translation.R`.

## Python setup

Tested with Python 3.12 on CPU. Create and activate a virtual environment before installing packages. The genotype likelihood and Boolean examples use the standard library. For the other examples, select the relevant lines.

```sh
python -m pip install numpy networkx scikit-learn joblib
python -m pip install "torch>=2.6" "transformers>=4.49,<5" safetensors
```

For PANDA, use a **separate** Python 3.12 environment. netZooPy 0.11.0 depends on older NumPy and uses pkg_resources.

```sh
python -m pip install "netZooPy==0.11.0" "pandas<3" "setuptools<81"
```

The language example uses [SmolLM2-135M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-135M-Instruct) for local forced-choice prediction. The first run downloads about 270 MB of weights. To run offline, pass a previously downloaded model directory as the first argument. The generated examples stay on the machine. This is a small prompt demonstration, with no claim about performance on other tasks.

## Method index

### Machine learning & AI

| Method | Script | Repository | Result |
|---|---|---|---|
| Convolutional neural networks (CNN) | [neural_series.py](https://github.com/YHZhang1992/Machine-Learning-Classification/blob/main/examples/atlas/neural_series.py) | [Machine-Learning-Classification](https://github.com/YHZhang1992/Machine-Learning-Classification) | weights.pt and forecast.csv · A trained 1D CNN with held-out predictions. |
| Incremental feature selection for classification | [validation.py](https://github.com/YHZhang1992/Machine-Learning-Classification/blob/main/examples/atlas/validation.py) | [Machine-Learning-Classification](https://github.com/YHZhang1992/Machine-Learning-Classification) | classification_increments.csv · Inner validation performance across feature counts and tuning values. |
| Incremental feature selection for regression | [validation.py](https://github.com/YHZhang1992/Machine-Learning-Classification/blob/main/examples/atlas/validation.py) | [Machine-Learning-Classification](https://github.com/YHZhang1992/Machine-Learning-Classification) | regression_increments.csv · Inner validation performance across feature counts and tuning values. |
| Large language model prediction and evaluation | [language_prediction.py](https://github.com/YHZhang1992/Generative-AI-trials/blob/main/examples/atlas/language_prediction.py) | [Generative-AI-trials](https://github.com/YHZhang1992/Generative-AI-trials) | predictions.csv · Forced-choice scores from a local 135M-parameter model. First run downloads about 270 MB. This tiny text task is an illustration only. |
| Longitudinal time-series machine learning | [neural_series.py](https://github.com/YHZhang1992/Machine-Learning-Classification/blob/main/examples/atlas/neural_series.py) | [Machine-Learning-Classification](https://github.com/YHZhang1992/Machine-Learning-Classification) | forecast.csv · Forecasts on unseen individuals at a later time, with a persistence baseline. |
| Nested cross-validation for classification | [validation.py](https://github.com/YHZhang1992/Machine-Learning-Classification/blob/main/examples/atlas/validation.py) | [Machine-Learning-Classification](https://github.com/YHZhang1992/Machine-Learning-Classification) | classification_outer.csv · Outer-fold scores and selected feature counts. |
| Nested cross-validation for regression | [validation.py](https://github.com/YHZhang1992/Machine-Learning-Classification/blob/main/examples/atlas/validation.py) | [Machine-Learning-Classification](https://github.com/YHZhang1992/Machine-Learning-Classification) | regression_outer.csv · Outer-fold scores and selected feature counts. |
| Tuned transferable classification model | [validation.py](https://github.com/YHZhang1992/Machine-Learning-Classification/blob/main/examples/atlas/validation.py) | [Machine-Learning-Classification](https://github.com/YHZhang1992/Machine-Learning-Classification) | classification_transfer.csv · Frozen pipeline predictions for a separate sample set. |
| Tuned transferable regression model | [validation.py](https://github.com/YHZhang1992/Machine-Learning-Classification/blob/main/examples/atlas/validation.py) | [Machine-Learning-Classification](https://github.com/YHZhang1992/Machine-Learning-Classification) | regression_transfer.csv · Frozen pipeline predictions for a separate sample set. |

### Mixed models & trials

| Method | Script | Repository | Result |
|---|---|---|---|
| Generalized linear mixed model (GLMM) | [clinical_visits.R](https://github.com/YHZhang1992/Longitudinal-Clinical-Biomarker-Analysis/blob/main/examples/atlas/clinical_visits.R) | [Longitudinal-Clinical-Biomarker-Analysis](https://github.com/YHZhang1992/Longitudinal-Clinical-Biomarker-Analysis) | GLMM.csv · Binary response with a participant random intercept. |
| Kaplan-Meier and Cox survival analysis | [time_to_event.R](https://github.com/YHZhang1992/Survival-analyses/blob/main/examples/atlas/time_to_event.R) | [Survival-analyses](https://github.com/YHZhang1992/Survival-analyses) | survival.pdf, hazard_ratios.csv and ph_diagnostics.csv · Survival curves and proportional hazards diagnostics. |
| Linear mixed-effects models (LMM) | [random_slopes.R](https://github.com/YHZhang1992/General-Mixed-Effects-Modeling/blob/main/examples/atlas/random_slopes.R) | [General-Mixed-Effects-Modeling](https://github.com/YHZhang1992/General-Mixed-Effects-Modeling) | fixed.csv, individual_lines.csv and variance_components.csv · Population effects and individual trajectories. |
| Mixed model for repeated measures (MMRM) | [clinical_visits.R](https://github.com/YHZhang1992/Longitudinal-Clinical-Biomarker-Analysis/blob/main/examples/atlas/clinical_visits.R) | [Longitudinal-Clinical-Biomarker-Analysis](https://github.com/YHZhang1992/Longitudinal-Clinical-Biomarker-Analysis) | MMRM.csv and visit_effects.csv · Visit-specific adjusted differences with Wald intervals. |
| dream for repeated-measures transcriptomics | [repeated_expression.R](https://github.com/YHZhang1992/General-workflow-for-transcriptomics-in-python/blob/main/examples/atlas/repeated_expression.R) | [General-workflow-for-transcriptomics-in-python](https://github.com/YHZhang1992/General-workflow-for-transcriptomics-in-python) | comparisons.csv · Gene-specific mixed-model effects and adjusted p-values in the dream columns. |
| limma duplicateCorrelation for blocked expression data | [repeated_expression.R](https://github.com/YHZhang1992/General-workflow-for-transcriptomics-in-python/blob/main/examples/atlas/repeated_expression.R) | [General-workflow-for-transcriptomics-in-python](https://github.com/YHZhang1992/General-workflow-for-transcriptomics-in-python) | comparisons.csv · Blocked limma effects with the shared within-person correlation. |

### Multi-omics integration

| Method | Script | Repository | Result |
|---|---|---|---|
| Supervised multi-omics integration with DIABLO | [diablo.R](https://github.com/YHZhang1992/Multi-Omics-Integration/blob/main/examples/atlas/diablo.R) | [Multi-Omics-Integration](https://github.com/YHZhang1992/Multi-Omics-Integration) | held_out.csv and loadings tables · Predictions for 30 held-out samples and block-specific loadings. |

### Network biology

| Method | Script | Repository | Result |
|---|---|---|---|
| Between-group network preservation analysis | [networks.R](https://github.com/YHZhang1992/Multi-Omics-Integration/blob/main/examples/atlas/networks.R) | [Multi-Omics-Integration](https://github.com/YHZhang1992/Multi-Omics-Integration) | preservation.csv · Module Zsummary and median rank. A small permutation count keeps this example fast. |
| Cross-omics consensus gene correlation networks | [networks.R](https://github.com/YHZhang1992/Multi-Omics-Integration/blob/main/examples/atlas/networks.R) | [Multi-Omics-Integration](https://github.com/YHZhang1992/Multi-Omics-Integration) | modules.csv · Consensus assignments across two matched feature spaces. |
| Gene regulatory networks and PANDA | [panda.py](https://github.com/YHZhang1992/Network-Analysis/blob/main/examples/atlas/panda.py) | [Network-Analysis](https://github.com/YHZhang1992/Network-Analysis) | weights.csv · PANDA scores for an abstract six-by-thirty network. Use a separate Python environment. |
| Protein–protein interaction networks for biomarker analysis | [network_markers.py](https://github.com/YHZhang1992/General-network-screening-and-visualization/blob/main/examples/atlas/network_markers.py) | [General-network-screening-and-visualization](https://github.com/YHZhang1992/General-network-screening-and-visualization) | ranking.csv · Observed neighborhood scores, permutation p-values and adjusted q-values. |
| REVEAL and gene correlation networks | [reveal.py](https://github.com/YHZhang1992/Network-Analysis/blob/main/examples/atlas/reveal.py) | [Network-Analysis](https://github.com/YHZhang1992/Network-Analysis) | rules.csv · Minimal Boolean inputs and correlations for exact, noise-free transitions. |
| Weighted gene co-expression network analysis (WGCNA) | [networks.R](https://github.com/YHZhang1992/Multi-Omics-Integration/blob/main/examples/atlas/networks.R) | [Multi-Omics-Integration](https://github.com/YHZhang1992/Multi-Omics-Integration) | modules.csv · Weighted network module memberships in the reference group. |

### Proteomics

| Method | Script | Repository | Result |
|---|---|---|---|
| Mass-spectrometry proteomics | [proteomics.R](https://github.com/YHZhang1992/Basic-Omics-Prep/blob/main/examples/atlas/proteomics.R) | [Basic-Omics-Prep](https://github.com/YHZhang1992/Basic-Omics-Prep) | MS_contrasts.csv · Differential abundance on the log intensity scale. |
| OLINK longitudinal proteomics | [proteomics.R](https://github.com/YHZhang1992/Basic-Omics-Prep/blob/main/examples/atlas/proteomics.R) | [Basic-Omics-Prep](https://github.com/YHZhang1992/Basic-Omics-Prep) | Olink_change_contrasts.csv · Paired NPX change at two visits compared across arms. |
| Proteomics across mass spectrometry, Olink and SomaScan | [proteomics.R](https://github.com/YHZhang1992/Basic-Omics-Prep/blob/main/examples/atlas/proteomics.R) | [Basic-Omics-Prep](https://github.com/YHZhang1992/Basic-Omics-Prep) | agreement.csv · Matched effects from three simulated assay scales. |
| SOMALogic differential proteomics | [proteomics.R](https://github.com/YHZhang1992/Basic-Omics-Prep/blob/main/examples/atlas/proteomics.R) | [Basic-Omics-Prep](https://github.com/YHZhang1992/Basic-Omics-Prep) | SomaLogic_contrasts.csv · Differential abundance from simulated RFU measurements. |

### Statistical genetics

| Method | Script | Repository | Result |
|---|---|---|---|
| Expression quantitative trait loci (eQTL) | [genetic_evidence.R](https://github.com/YHZhang1992/Multi-Omics-Integration/blob/main/examples/atlas/genetic_evidence.R) | [Multi-Omics-Integration](https://github.com/YHZhang1992/Multi-Omics-Integration) | eQTL.csv · Expression associations in an independent synthetic cohort. |
| GWAS, eQTL and pQTL colocalization | [genetic_evidence.R](https://github.com/YHZhang1992/Multi-Omics-Integration/blob/main/examples/atlas/genetic_evidence.R) | [Multi-Omics-Integration](https://github.com/YHZhang1992/Multi-Omics-Integration) | posteriors.csv · H4 for shared signals and H3 for distinct signals. |
| Genome-wide association studies (GWAS) | [genetic_evidence.R](https://github.com/YHZhang1992/Multi-Omics-Integration/blob/main/examples/atlas/genetic_evidence.R) | [Multi-Omics-Integration](https://github.com/YHZhang1992/Multi-Omics-Integration) | GWAS.csv · Per-variant associations for a quantitative trait with a covariate. |
| Germline genetic variant calling | [genotype_likelihoods.py](https://github.com/YHZhang1992/Basic-Omics-Prep/blob/main/examples/atlas/genotype_likelihoods.py) | [Basic-Omics-Prep](https://github.com/YHZhang1992/Basic-Omics-Prep) | sites.csv and variants.csv · Diploid likelihoods and calls for fictional sites. The example starts from synthetic allele counts. |
| Protein quantitative trait loci (pQTL) | [genetic_evidence.R](https://github.com/YHZhang1992/Multi-Omics-Integration/blob/main/examples/atlas/genetic_evidence.R) | [Multi-Omics-Integration](https://github.com/YHZhang1992/Multi-Omics-Integration) | pQTL.csv · Protein associations with a distinct simulated signal. |

### Transcriptomics & splicing

| Method | Script | Repository | Result |
|---|---|---|---|
| Alternative splicing and differential transcript usage | [splicing.R](https://github.com/YHZhang1992/General-workflow-for-transcriptomics-in-python/blob/main/examples/atlas/splicing.R) | [General-workflow-for-transcriptomics-in-python](https://github.com/YHZhang1992/General-workflow-for-transcriptomics-in-python) | differential_usage.csv · Change in isoform usage and false discovery rates for simulated two-isoform events. |
| Bulk and single-cell transcriptomics | [expression.R](https://github.com/YHZhang1992/General-workflow-for-transcriptomics-in-python/blob/main/examples/atlas/expression.R) | [General-workflow-for-transcriptomics-in-python](https://github.com/YHZhang1992/General-workflow-for-transcriptomics-in-python) | bulk_contrasts.csv and donor_contrasts_X.csv · Bulk expression and cell-type summaries by donor. |
| Bulk transcriptomics GSVA | [expression.R](https://github.com/YHZhang1992/General-workflow-for-transcriptomics-in-python/blob/main/examples/atlas/expression.R) | [General-workflow-for-transcriptomics-in-python](https://github.com/YHZhang1992/General-workflow-for-transcriptomics-in-python) | pathway_scores.csv and pathway_contrasts.csv · GSVA scores for three fictional gene sets. |
| Human-to-mouse transcriptomic translation | [translation.R](https://github.com/YHZhang1992/Comprehensive-MoA-Exploration/blob/main/examples/atlas/translation.R) | [Comprehensive-MoA-Exploration](https://github.com/YHZhang1992/Comprehensive-MoA-Exploration) | aligned.csv and summary.csv · One-to-one ortholog coverage, directional agreement and rank correlation. |
| Perturb-seq analysis | [replicate_contrasts.R](https://github.com/YHZhang1992/Perturb-Seq-Workflow/blob/main/examples/atlas/replicate_contrasts.R) | [Perturb-Seq-Workflow](https://github.com/YHZhang1992/Perturb-Seq-Workflow) | paired_effects.csv · Paired contrasts for anonymous labels, starting with replicate-level synthetic aggregates. |
| Single-cell RNA-seq analysis | [cell_profiles.R](https://github.com/YHZhang1992/Single-Cell-RNA-Sequencing/blob/main/examples/atlas/cell_profiles.R) | [Single-Cell-RNA-Sequencing](https://github.com/YHZhang1992/Single-Cell-RNA-Sequencing) | cells.csv, representation.csv and clusters.pdf · PCA, clustering and donor representation. |

### Visualization

| Method | Script | Repository | Result |
|---|---|---|---|
| General scientific visualization | [clinical_visits.R](https://github.com/YHZhang1992/Longitudinal-Clinical-Biomarker-Analysis/blob/main/examples/atlas/clinical_visits.R) | [Longitudinal-Clinical-Biomarker-Analysis](https://github.com/YHZhang1992/Longitudinal-Clinical-Biomarker-Analysis) | visits.pdf · A trajectory chart paired with an effect-size and interval plot. |
| Longitudinal biomarker visualization | [clinical_visits.R](https://github.com/YHZhang1992/Longitudinal-Clinical-Biomarker-Analysis/blob/main/examples/atlas/clinical_visits.R) | [Longitudinal-Clinical-Biomarker-Analysis](https://github.com/YHZhang1992/Longitudinal-Clinical-Biomarker-Analysis) | visits.pdf · Adjusted group trajectories over four visits. |

## Scope

All examples use invented measurements, abstract identifiers or generated text. The allelic example begins with simulated counts at fictional sites. The replicate example begins with already aggregated counts. The proteomics examples illustrate platform-like scales. The small networks, resampling counts and simple synthetic effect structures are designed for teaching. They do not establish clinical or biological validity.

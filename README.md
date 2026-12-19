# Yu-Hang Zhang — portfolio

A static, responsive personal website for GitHub Pages. It has no build step or runtime dependencies.

[Portfolio](https://yhzhang1992.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=8SV7IWsAAAAJ&hl=en) · [ORCID](https://orcid.org/0000-0003-3825-0796) · [LinkedIn](https://www.linkedin.com/in/yu-hang-zhang-422081a1/)

## [Methods and public examples](https://yhzhang1992.github.io/#methods)

[Browse 39 methods with runnable synthetic examples, setup instructions and expected outputs](SYNTHETIC_METHODS.md)

Each row links an analytical question to selected examples or references. Code examples illustrate specific parts of the topic.

| Area | Question | Selected resources |
| --- | --- | --- |
| Statistical genetics | Which genetic signals connect a trait to a molecular change? | [Lung multi-omics study](https://doi.org/10.1165/rcmb.2022-0302OC) · [QTL examples](https://github.com/YHZhang1992/Multi-Omics-Integration) |
| Transcriptomics & splicing | How well does a mouse model reflect human disease? | [Cross-species example](https://github.com/YHZhang1992/Comprehensive-MoA-Exploration) · [Single-cell workflow](https://github.com/YHZhang1992/Single-Cell-RNA-Sequencing) |
| Proteomics | Which protein signals replicate in a second cohort? | [Plasma study](https://doi.org/10.1016/j.ebiom.2025.105800) · [Lung tissue study](https://pubmed.ncbi.nlm.nih.gov/34668408/) |
| Multi-omics integration | Which features carry related information across assays? | [Integration repository](https://github.com/YHZhang1992/Multi-Omics-Integration) · [DIABLO reference](https://mixomics.org/mixdiablo/) |
| Network biology | Which relationships persist across tissues or groups? | [Interaction networks](https://github.com/YHZhang1992/General-network-screening-and-visualization) · [PANDA paper](https://pubmed.ncbi.nlm.nih.gov/23741402/) · [REVEAL paper](https://pubmed.ncbi.nlm.nih.gov/9697168/) |
| Mixed models & trials | How should repeated observations from one person be represented? | [Longitudinal examples](https://github.com/YHZhang1992/Longitudinal-Clinical-Biomarker-Analysis) · [Mixed models](https://github.com/YHZhang1992/General-Mixed-Effects-Modeling) |
| Machine learning & AI | Can a model predict outcomes for new patients or future visits? | [Classification workflow](https://github.com/YHZhang1992/Machine-Learning-Classification) · [Decision support example](https://github.com/YHZhang1992/Generative-AI-trials) |
| Visualization | Which comparison should a reader see first? | [Network visualization](https://github.com/YHZhang1992/General-network-screening-and-visualization) |

## [Academic service](https://yhzhang1992.github.io/#service)

Five editorial appointments across four journals covered multi-omics, cancer immunotherapy, epigenetic biomarkers and deep learning in precision medicine. [ORCID](https://orcid.org/0000-0003-3825-0796) documents 14 peer reviews across eight journals from 2019 to 2022.

## Preview locally

```sh
python3 -m http.server 4173
```

Open `http://localhost:4173`.

## Publish to GitHub Pages

Create the public repository `YHZhang1992.github.io` under the `YHZhang1992` account. Push these files to its `main` branch. In **Settings → Pages**, set **Build and deployment → Source** to **Deploy from a branch**, then select `main` and `/ (root)`. The site URL will be `https://YHZhang1992.github.io/` once GitHub finishes publishing.

All featured projects link only to public repositories. Publications link to their DOI pages; the publications, social profiles, and contact email are deliberately public-facing.

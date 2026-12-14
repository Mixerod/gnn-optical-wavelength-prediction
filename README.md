# Hybrid Graph Neural Networks for Absorption & Emission Wavelength Prediction

![Overview](assets/overview.png)

Predicting the maximum absorption (λ<sub>abs</sub>) and emission (λ<sub>ems</sub>) wavelengths of organic
fluorescent compounds directly from molecular structure, as a fast alternative to TD-DFT calculations.

This repository presents the research behind:

> Nguyen DP, **Le QM**, Tran HTP, Le PT, Nguyen TVT.
> *Enhanced Prediction of Absorption and Emission Wavelengths of Organic Compounds through Hybrid Graph Neural Network Architectures.*
> **ACS Omega** 2025; 10(42): 50643–50651.
> DOI: [10.1021/acsomega.5c08722](https://doi.org/10.1021/acsomega.5c08722) ·
> Open access: [PMC12573182](https://pmc.ncbi.nlm.nih.gov/articles/PMC12573182/)

It grew out of the undergraduate thesis *"Applying Graph Neural Network models to predict the maximum absorption
and emission wavelengths of organic compounds"* (HCMC University of Technology and Education, 2025),
co-authored by Le Minh Quyet and Tran Thi Phuong Hoa under the supervision of Dr. Nguyen Phat Dat.

## Key results

| Target | Best R² (test set) |
| --- | --- |
| Maximum absorption wavelength | up to **0.92** |
| Maximum absorption wavelength, with explicit solvent fingerprints | **0.96** |
| Maximum emission wavelength | up to **0.83** |
| Solvent-specific subsets (e.g. methanol) | ≈ **0.99** |

- Dataset: **6,428** unique chromophores with experimental absorption data and **6,407** with emission data,
  curated from **20,236** raw literature entries.
- Combining a molecular graph with a molecular fingerprint consistently beat either representation alone.
- For absorption, the **MolGraphConv featurizer + Avalon fingerprint** pair performed best, and adding an
  **RDKit solvent fingerprint** raised test R² to 0.96; for emission, **DMPNN featurizer + Avalon fingerprint**
  gave the strongest model (test R² 0.83).

See the paper for full tables, error metrics and figures.

## Approach

```
Chromophore SMILES ─┬─► molecular graph (MGCF / DMPNNF / PMGF) ──► graph conv blocks ──► embedding ─┐
                    └─► chromophore fingerprint (Avalon, Morgan, …) ──► MLP blocks ──► embedding ─┼─► concatenate ──► predictor block ──► λabs,max or λems,max
Solvent SMILES ────────► solvent fingerprint (RDKit FP) ──► MLP blocks ──► embedding ────────────┘
                                                                     (solvent branch: absorption model)
```

1. **Data curation**: collect experimental absorption/emission maxima, standardize SMILES, remove invalid,
   duplicated and inconsistent records.
2. **Featurization**: graph featurizers (MolGraphConv, DMPNN, PAGTN) and a range of fingerprints and descriptors.
3. **Model**: hybrid architecture. The molecular graph goes through graph convolution blocks (GATConv, GATv2Conv,
   TransformerConv and GeneralConv were compared; the final absorption model uses TransformerConv), the
   fingerprint goes through MLP blocks, and a separate MLP encodes the solvent fingerprint. The embeddings are
   concatenated and passed to a predictor block of 0–3 linear layers. Targets are scaled to 0–1; models are
   trained with Adam on a 60/20/20 split grouped by chromophore, and absorption and emission are tuned separately.
4. **Evaluation**: MAE, RMSE and R², compared across featurizer pairs and model architectures with statistical
   testing (normality tests, ANOVA, paired t-tests), plus per-family evaluation on BODIPY, coumarin and cyanine dyes.

## My contribution

As co-author of the thesis and second author of the paper, I worked on:

- **Data**: collecting, cleaning and standardizing the absorption and emission dataset.
- **Featurizer screening**: training and comparing models across graph featurizer × fingerprint combinations
  for both absorption and emission.
- **Model optimization**: comparing graph-layer types and hybrid architectures and selecting the best configuration.
- **Statistical analysis**: normality tests, ANOVA and paired t-tests to decide which differences were significant.
- **Chemical-family analysis**: evaluating 19 model configurations on individual fluorophore families.
- **Writing**: the thesis report.

## Tooling and credit

Model training was carried out with **[GNN-webui](https://github.com/phatdatnguyen/GNN-webui)**, a publicly
available Gradio application for hybrid and 3D graph neural networks developed by **Dr. Nguyen Phat Dat**.
All credit for that software belongs to its author; it is not redistributed here.

Main libraries: Python, PyTorch, PyTorch Geometric, RDKit, DeepChem, scikit-learn, pandas.

## Citation

```bibtex
@article{nguyen2025hybridgnn,
  title   = {Enhanced Prediction of Absorption and Emission Wavelengths of Organic Compounds through Hybrid Graph Neural Network Architectures},
  author  = {Nguyen, Dat P. and Le, Quyet M. and Tran, Hoa T. P. and Le, Phuc T. and Nguyen, Tin V. T.},
  journal = {ACS Omega},
  volume  = {10},
  number  = {42},
  pages   = {50643--50651},
  year    = {2025},
  doi     = {10.1021/acsomega.5c08722}
}
```

## Contact

Le Minh Quyet · Cheminformatics & molecular machine learning · open to freelance work on chemical data cleaning,
RDKit featurization and QSAR/QSPR modeling.

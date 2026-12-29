# Ishitta Sarkar

Bioinformatics and computational biology

[Website](https://ishitta-sarkar.github.io) · [ORCID 0009-0008-1028-6010](https://orcid.org/0009-0008-1028-6010) · [Google Scholar](https://scholar.google.com/citations?user=xJ_ju80AAAAJ)

I work on computational methods in disease biology and molecular modelling, with a focus on breast-cancer transcriptomics, machine learning for biomarkers, viral and phage genomics, and structure-based modelling of protein–ligand complexes. I am applying for PhD training and research roles in bioinformatics and computational biology.

## Research interests

- Cancer transcriptomics (TNBC, ER+ breast cancer)
- Machine learning for biomarkers
- Viral genomic surveillance and phylogenetics
- Phage biology
- Molecular docking and MD simulation

## Selected work

### [Cross-platform scRNA-seq batch integration benchmark](https://github.com/Ishitta-Sarkar/scrna-batch-integration-benchmark)

Comparison of five ways of integrating single-cell RNA-seq data from different sequencing platforms (PCA, linear regression, ComBat, an MNN-style correction and Harmony) on the human pancreas benchmark from Luecken et al. 2022 (16,382 cells, 9 batches, 6 platforms). Harmony scored best on scIB-inspired integration metrics (0.716 versus 0.521 for uncorrected PCA), but this did not carry over to downstream tasks. When each platform was held out in turn, logistic regression on uncorrected genes reached a mean macro-F1 of 0.938 and kNN on Harmony 0.860, although no paired difference across the six folds was statistically significant. In eight experiments where one cell type was missing from the reference, Harmony mixed those unseen cells into reference populations more than ComBat did relative to a matched control (ratio 0.318 versus 0.161). Logistic regression on uncorrected genes detected unseen cells best (AUROC 0.972).

### [Single-cell RNA-seq pseudobulk DE benchmark](https://github.com/Ishitta-Sarkar/scrna-pseudobulk-de-benchmark)

Reproducible benchmark comparing cell-level differential expression tests against donor-level pseudobulk methods (edgeR and DESeq2) on the eight-donor Kang et al. (2018) human PBMC dataset (GEO GSE96583, 24,673 QC-filtered singlets across four cell types). Across all 35 balanced 4-versus-4 unstimulated donor splits, cell-level tests called false positives at FDR < 0.05 in every split and cell type (median 283 genes in CD14+ monocytes for Wilcoxon), whereas pseudobulk methods had a median of 0. Under IFN-beta stimulation, every method recovered all 12 canonical interferon-stimulated genes, with paired donor designs calling more genes than unpaired designs. Cell-level false positives scaled from a median of 1 gene at 25 cells per donor to 283 with all cells, while pseudobulk stayed low (with the 25-cell edgeR exception of median 3 documented in the README).

### [SANJIVANI evidence graph](https://github.com/Ishitta-Sarkar/sanjivani-evidence-graph)

Evidence-tagged network of diseases, genes, proteins, pathways and drugs, with entity search, multi-hop path exploration, heuristic confidence scoring, evidence filters and report export. Python, NetworkX, PyVis and Streamlit. The public release is a research prototype on a demonstration-scale dataset. [Live demo](https://sanjivani-evidence-graph.streamlit.app/).

### [TNBC transcriptomic biomarker analysis](https://github.com/Ishitta-Sarkar/ai-biomarker-discovery)

Differential expression between triple-negative and other breast tumours in GSE76275 (198 TNBC, 67 non-TNBC), with an elastic-net classifier tested on 721 independent TCGA-BRCA tumours. The ranking transfers (external ROC AUC 0.942); the fixed probability cut-off does not, and internal GSE76275 scores are reported as batch-confounded.

### Cyclooxygenase structural studies

Connected repositories: redock a known inhibitor, test whether docking scores can discriminate the two isoforms, test the pose under molecular dynamics, and compare how the ligand parameters for that simulation can be obtained.

#### [COX-2 celecoxib redocking](https://github.com/Ishitta-Sarkar/cox2-celecoxib-redocking)

Celecoxib redocked into murine COX-2 (PDB 3LN1) with AutoDock Vina, reproducing the crystallographic pose to 0.509 Å heavy-atom RMSD. A six-ligand panel docked against COX-1 and COX-2 separates the coxibs from non-selective NSAIDs; the finer experimental ordering is not reproduced. One command reruns the workflow.

#### [COX-1 versus COX-2 selectivity cross-docking](https://github.com/Ishitta-Sarkar/cox-selectivity-crossdocking)

Nine NSAIDs docked with AutoDock Vina into 14 crystal structures (five ovine COX-1 and nine COX-2, murine and human): 126 receptor–ligand pairs. Redocking controls recovered the crystal pose to within 2 Å in 11 of 14 structures (median RMSD 1.22 Å). Mean ΔVina favoured COX-2 for celecoxib (−2.94 kcal/mol), rofecoxib (−1.08) and indomethacin (−0.81). Against the COX-2/COX-1 selectivity ratios of Warner et al. (1999) the rank correlation is Spearman ρ = +0.23 (p = 0.55, n = 9), which is not distinguishable from no agreement. Receptor structure choice is a larger effect than the ligand: celecoxib scores range from −5.3 to −10.7 kcal/mol across the five COX-1 structures. Docking scores alone do not reproduce experimental selectivity.

#### [Molecular dynamics of the COX-2 / celecoxib complex](https://github.com/Ishitta-Sarkar/gromacs-cox2-md)

All-atom GROMACS 2026.3 simulation of the 3LN1 chain A complex with the redocked celecoxib pose. AMBER99SB-ILDN and TIP3P, with ligand parameters from GAFF2 and AM1-BCC charges. The system has 68,765 atoms and 19,914 waters, and was taken through minimisation, 100 ps NVT, 200 ps NPT and 0.3 ns of unrestrained production at a 2 fs step. Backbone RMSD mean 1.00 Å; ligand RMSD to the crystal pose mean 0.86 Å; radius of gyration 24.37 ± 0.09 Å; 1.90 hydrogen bonds per frame, with the Arg499–sulfonamide contact present in 67.7% of frames; 17 of 20 crystal contact-shell residues retained in at least half of the frames. The 0.3 ns run is short and not converged; it shows pose stability on that timescale, not sampling. The scripts are written to run longer on a GPU.

#### [Ligand parameterisation for molecular dynamics](https://github.com/Ishitta-Sarkar/ligand-parameterisation)

Five drug molecules (celecoxib, ibuprofen, indomethacin, aspirin and caffeine), eight species in all because the three carboxylic acids are treated both neutral and as the carboxylate, were parameterised for GROMACS by two licence-free routes: GAFF2 with AM1-BCC charges, and OpenFF Sage 2.2.1 with AM1-BCC charges. The two routes agree on charges to within 0.013 e per atom; MMFF94 charges differ from AM1-BCC by 0.065 to 0.153 e RMSD per molecule. All 17 topologies were minimised, checked against GFN2-xTB geometries and run for 500 ps in vacuum, and the 16 GAFF2 and Sage topologies were also run for 500 ps in TIP3P water with no LINCS warnings. One archived SwissParam result, for neutral aspirin, is analysed: its ester angle target is 95.3° against 121.29° in GAFF2. Other SwissParam molecules and CGenFF are documented as procedures, not run. The README tables are rebuilt from the results files by the test suite.

### [Parkinson's voice biomarker ML](https://github.com/Ishitta-Sarkar/parkinsons-voice-biomarker-ml)

Classification of Parkinson's disease from biomedical voice measurements in the [UCI Parkinson's dataset](https://archive.ics.uci.edu/dataset/174/parkinsons), scored with subject-grouped cross-validation so test folds are people the model has not seen.

### [COVID-19 Mpro phytochemical docking](https://github.com/Ishitta-Sarkar/covid-mpro-phytochemical-docking)

Docking of five plant-derived compounds against SARS-CoV-2 main protease. Pose recovery is checked on the non-covalent complex PDB 6W63; PDB 6LU7 is kept as a covalent-complex negative control. The X77 redock reaches 0.915 Å heavy-atom RMSD. Scores are AutoDock Vina values from a scripted run, not measured affinities.

### More repositories

- [Bioprocess yield modelling](https://github.com/Ishitta-Sarkar/bioprocess-yield-optimization-ml): cross-validation on a published 29-run Box–Behnken fermentation design
- [Nanotoxicity nano-QSAR reanalysis](https://github.com/Ishitta-Sarkar/nanotoxicity-predictor): leave-one-out fits on two published metal-oxide tables
- [Drug-likeness screening](https://github.com/Ishitta-Sarkar/computational-drug-discovery-platform): Lipinski, Veber and QED filters on PubChem structures
- [Disease–gene explorer](https://github.com/Ishitta-Sarkar/disease-gene-explorer): Open Targets gene–disease associations
- [Bioinformatics core toolkit](https://github.com/Ishitta-Sarkar/bioinformatics-core-toolkit): DNA sequence utilities checked against Biopython

Each repository states its question, data sources and limitations, and includes its results tables, tests, continuous integration and a `CITATION.cff`.

## Education

- M.Tech in Bioinformatics (in progress, expected 2028)
- B.Tech Biotechnology (Honours), Dr. A.P.J. Abdul Kalam Technical University, 2022–2026

## Record

- Seven first-author manuscripts submitted to journals
- Indian patent application filed (2026)
- ANVESHAN 2026: winner, interdisciplinary domain (first round); proceeding to zone level. Project on insulin integrity monitoring; mentor Dr. Vandana Guleria
- Presented at SCOPEX Rising Star
- Awards for oral presentations at research events

## Publications

The full list is on [ORCID](https://orcid.org/0009-0008-1028-6010).

- *Evaluating the Renoprotective Effects of Pharmacological Interventions in Diabetic Kidney Disease: A Comparative Study.* Kidneys, 2026. [doi:10.65327/kidneys.v15i1.622](https://doi.org/10.65327/kidneys.v15i1.622)
- *Analytical Evaluation of Nanomaterials in Biological Systems: Synthesis, Characterisation, and Translational Applications in Medicine and Environmental Health.* Journal of Applied Bioanalysis, 2025. [doi:10.53555/jab.v11i8.1885](https://doi.org/10.53555/jab.v11i8.1885)

## Skills

**Programming and data analysis.** Python, pandas, NumPy, scikit-learn, Matplotlib, Jupyter.

**Bioinformatics.** Differential expression and GEO/TCGA data handling; cheminformatics (RDKit); biological networks (NetworkX, PyVis); molecular docking (AutoDock Vina); molecular dynamics simulation (GROMACS); structure visualisation (PyMOL).

**Research software.** Git and GitHub, continuous integration, pytest, Streamlit.

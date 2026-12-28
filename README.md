# CRC-MLNet
### A Hybrid Machine Learning Framework with Multi-Step Feature Selection for Identifying Key Biomarkers and Therapeutic Targets in Colorectal Cancer

## Overview

CRC-MLNet is a research repository dedicated to the identification and analysis of potential diagnostic biomarkers associated with Colorectal Cancer (CRC) using an integrated machine learning and bioinformatics approach.

This repository provides the datasets, processed gene expression profiles, feature selection results, Weighted Gene Co-expression Network Analysis (WGCNA) outputs, Gene Ontology (GO) enrichment results, and computational parameters associated with the research.

The primary objective of this repository is to support research transparency, facilitate reproducibility, and provide useful resources for further investigation of CRC-associated molecular biomarkers.

## Repository Contents

The repository contains the following datasets and supplementary materials:

### 1. Data Preprocessing and Normalization

| File | Description |
|---|---|
| `After_combat.csv` | Gene expression dataset after ComBat batch-effect correction. |
| `RMA.txt` | RMA-related normalized gene expression data. |
| `Merged_ALL_dataset_common_gene_before_com...` | Merged dataset containing common genes before the relevant processing stage. |
| `Merged_ALL_dataset_common_gene_after_com...` | Merged dataset containing common genes after the relevant processing stage. |

### 2. Feature Selection Results

| File | Description |
|---|---|
| `Feature_selection(ANOVA).csv` | Feature selection results using ANOVA. |
| `Feature_selection(MI).csv` | Feature selection results using Mutual Information (MI). |
| `Feature_selection(ReliefF).csv` | Feature selection results using the ReliefF algorithm. |
| `EPC rank.csv` | Feature ranking results based on EPC. |

### 3. Weighted Gene Co-expression Network Analysis (WGCNA)

| File | Description |
|---|---|
| `WGCNA_txt.txt` | WGCNA-related analysis results. |
| `WGCNA Gene Module Summary.csv` | Summary of identified gene co-expression modules. |

### 4. Gene Ontology (GO) Enrichment Analysis

The repository includes functional enrichment results across three major Gene Ontology categories:

| File | Description |
|---|---|
| `GO_Biological_Process_2026_table.txt` | Biological Process (BP) enrichment results. |
| `GO_Cellular_Component_2026_table.txt` | Cellular Component (CC) enrichment results. |
| `GO_Molecular_Function_2026_table.txt` | Molecular Function (MF) enrichment results. |
| `Go_plot.txt` | Data associated with GO enrichment visualization. |

### 5. Model Configuration and Computational Parameters

| File | Description |
|---|---|
| `Model computational parameters.txt` | Computational parameters and model configuration details. |

## Research Workflow

The research framework incorporates multiple computational and bioinformatics techniques, including:

1. Gene expression data collection and preprocessing.
2. Gene expression normalization and batch-effect correction.
3. Identification of common genes across datasets.
4. Weighted Gene Co-expression Network Analysis (WGCNA).
5. Multi-stage feature selection and gene ranking.
6. Machine learning-based biomarker identification and classification.
7. Gene Ontology enrichment analysis for biological interpretation.

## Data Sources

The gene expression datasets used in this research were obtained from the Gene Expression Omnibus (GEO), a public repository of functional genomics data.

## Data and Code Availability

All currently uploaded datasets, processed data, supplementary analysis results, and computational resources are available in this repository.

Additional implementation scripts and experimental details may be included as they become available.

## Citation

If you use this repository or its associated resources in your research, please cite the corresponding research article:

**Title:** [Insert research article title]

**Authors:** [Insert author names]

**Journal:** [Insert journal name]

**DOI:** [Insert DOI, when available]

## Disclaimer

This repository is intended for academic and research purposes. The identified biomarkers and computational predictions represent research findings and should not be interpreted as clinically validated diagnostic tools or therapeutic recommendations.

## Contact

For questions, collaboration, or further information regarding this research, please contact the corresponding author.

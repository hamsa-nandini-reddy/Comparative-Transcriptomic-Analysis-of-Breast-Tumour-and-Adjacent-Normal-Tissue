# Paired Transcriptomic Analysis of Breast Tumour and Adjacent Normal Tissue

**A computational investigation of differential gene expression and functional pathway enrichment using paired breast tissue RNA-seq data.**

## Project Overview

Breast cancer is a molecularly heterogeneous disease involving alterations in gene-expression programmes associated with cellular proliferation, differentiation, metabolism, signalling and tumour progression.

Understanding the transcriptional differences between tumour tissue and adjacent normal tissue can provide insight into the molecular processes associated with breast cancer.

This project presents a paired transcriptomic analysis of breast tumour and adjacent normal tissue using publicly available RNA-sequencing data from the Gene Expression Omnibus (GEO).

The analysis integrates differential gene-expression testing with functional enrichment analysis to investigate transcriptional changes and identify biological pathways associated with the tumour samples.

## Research Question

**Which genes and biological pathways show significant expression differences between breast tumour tissue and matched adjacent normal tissue, and what biological processes are represented by these transcriptional changes?**

## Research Objectives

- Analyse publicly available paired breast tumour and adjacent normal tissue RNA-seq data.
- Perform quality assessment and exploratory analysis of the expression dataset.
- Identify differentially expressed genes while accounting for patient-level pairing.
- Investigate tumour-associated upregulated and downregulated genes.
- Perform functional enrichment analysis to identify associated biological processes and pathways.
- Examine relationships between enriched terms across multiple biological annotation resources.
- Develop a reproducible computational workflow with documented results and limitations.

## Dataset and Study Design

**Data source:** NCBI Gene Expression Omnibus (GEO)

**GEO accession:** GSE227679

**Study design:** Paired breast tumour and adjacent normal tissue samples.

| Dataset characteristic | Description |
|---|---:|
| Patients | 22 |
| Tumour samples | 22 |
| Adjacent normal samples | 22 |
| Total samples | 44 |
| Genes tested | 28,220 |

The dataset contains matched tumour and adjacent normal tissue samples from the same 22 patients.

This paired design allows the analysis to account for patient-level differences rather than treating all samples as independent observations.

## Computational Methodology

The project follows a multi-stage RNA-seq analysis workflow.

### 1. Dataset Preparation and Quality Assessment

The expression data and associated sample metadata were processed to establish a consistent analysis structure.

Quality assessment included:

- Sample and metadata inspection.
- Gene-count distribution assessment.
- Library-size comparison.
- Sample-level exploratory analysis.
- Principal component analysis (PCA).

### 2. Paired Differential Gene Expression Analysis

Differential expression analysis was performed using **PyDESeq2**, based on a negative-binomial modelling framework.

The experimental design was:

`~ patient_id + tissue_type`

This model accounts for patient-level variation while estimating the expression difference associated with tissue type.

The analysis compared breast tumour samples against their matched adjacent normal samples.

Multiple-testing correction was performed using the Benjamini–Hochberg procedure.

Genes were evaluated using:

- Log2 fold change.
- Raw p-values.
- Adjusted p-values.
- Statistical significance.
- Direction of differential expression.

### 3. Identification of Differentially Expressed Genes

Genes were separated according to their expression direction:

- **Tumour-upregulated genes:** higher expression in tumour tissue.
- **Tumour-downregulated genes:** lower expression in tumour tissue.

A stricter subset was also examined using an adjusted p-value threshold and an absolute log2 fold-change threshold.

### 4. Functional Enrichment Analysis

Functional enrichment analysis was conducted using **g:Profiler** to investigate the biological annotations represented by the differentially expressed genes.

Upregulated and downregulated gene sets were analysed separately.

The annotation resources included:

- Gene Ontology – Biological Process (GO:BP).
- Reactome.
- KEGG.

The analysis also examined overlaps and intersections among enriched biological terms to help identify recurring functional themes.

### 5. Visualization and Interpretation

The workflow generated visualizations to support interpretation of the expression and enrichment results.

These included:

- PCA plot.
- Volcano plot.
- MA plot.
- Gene-expression heatmap.
- Functional enrichment visualizations and summary tables.

## Key Results

The paired differential-expression analysis identified substantial transcriptional differences between breast tumour and matched adjacent normal tissue.

### Differential Expression Results

| Analysis metric | Result |
|---|---:|
| Total genes tested | 28,220 |
| Genes with adjusted p-value below 0.05 | 5,216 |
| Tumour-upregulated genes | 2,189 |
| Tumour-downregulated genes | 3,027 |
| Significant genes with absolute log2FC ≥ 1 | 2,638 |

These results indicate that both increased and decreased gene-expression patterns were observed in the tumour samples.

### Functional Enrichment Results

The upregulated and downregulated gene sets were analysed separately using g:Profiler.

| Enrichment metric | Upregulated set | Downregulated set |
|---|---:|---:|
| Input genes | 2,189 | 3,027 |
| Recognised gene identifiers | 2,178 | 2,981 |
| Significant enrichment terms | 2,593 | 1,872 |

The enrichment analysis included GO Biological Process, Reactome and KEGG annotations.

The resulting terms provide functional context for the observed transcriptional differences. Enrichment terms are not equivalent to independently validated biological mechanisms, and overlapping or redundant annotations may represent related processes.

## Repository Contents

The repository contains the computational notebooks, analysis outputs, figures and supporting documentation.

```text
Paired-Breast-Tumour-Transcriptomic-Analysis/
│
├── README.md
│
├── notebooks/
│   ├── Comparative_Transcriptomic_Analysis.ipynb
│   └── Functional_Enrichment_Analysis.ipynb
│
├── results/
│   ├── differential_expression/
│   ├── functional_enrichment/
│   └── pathway_intersections/
│
├── figures/
│   ├── PCA plot
│   ├── Volcano plot
│   ├── MA plot
│   └── Gene-expression heatmap
│
├── biological_interpretation/
│
├── research_summary.pdf
├── references.md
├── data_provenance.md
└── project_status.md
```

*The directory structure above describes the intended organization. Actual filenames and subfolders should be kept consistent with the uploaded repository.*

## Tools and Technologies

| Tool | Application |
|---|---|
| Python | Computational analysis |
| Google Colab | Cloud-based analysis environment |
| Pandas | Data processing and manipulation |
| NumPy | Numerical computation |
| PyDESeq2 | Differential gene-expression analysis |
| g:Profiler | Functional enrichment analysis |
| Matplotlib | Scientific visualization |
| Seaborn | Statistical data visualization |
| GEO | Public gene-expression dataset source |

## Reproducibility

The repository includes the executed computational notebooks and supporting result files.

The main notebook documents the transcriptomic analysis, including dataset preparation, quality assessment, paired differential-expression modelling and visualization.

The functional enrichment workflow and its associated outputs are also included.

The analysis can be explored through the notebooks and the exported result tables.

## Scientific Interpretation

This project investigates transcriptional differences between breast tumour and matched adjacent normal tissue using a paired analysis framework.

The combination of differential gene-expression analysis and functional enrichment provides two complementary levels of investigation:

1. **Gene-level analysis:** identifies individual genes with statistically significant expression differences.
2. **Functional-level analysis:** examines biological annotations and pathways represented by the identified gene sets.

Together, these approaches provide an exploratory overview of transcriptional changes associated with the tumour samples.

## Limitations

The results should be interpreted within the limitations of the dataset and computational methodology.

- The analysis includes 22 matched patient pairs, which limits the size and diversity of the study population.
- Adjacent normal tissue is not equivalent to tissue obtained from healthy, cancer-free individuals.
- Bulk RNA-seq measurements represent mixtures of cell populations and do not resolve cell-type-specific expression.
- Differential expression identifies statistical associations and does not establish causation.
- Functional enrichment depends on the input gene sets, identifier mapping and available annotation databases.
- Enriched terms can overlap and may contain redundant biological annotations.
- The findings have not been independently validated in an external patient cohort.
- No experimental validation or clinical utility assessment was performed.

Therefore, the identified genes and enriched pathways should be considered exploratory findings rather than clinically validated biomarkers or therapeutic targets.

## Future Directions

Potential extensions of this work include:

- External validation using independent breast cancer RNA-seq datasets.
- Investigation of molecular subtypes of breast cancer.
- Integration of transcriptomic findings with genomic and clinical information.
- More detailed analysis of selected genes and biological pathways.
- Investigation of cell-type-specific expression using suitable single-cell datasets.
- Development of interpretable computational models for studying tumour-associated expression patterns.

## Author

**N. Hamsa Nandini Reddy**  
B.Tech Biotechnology  
Chaitanya Bharathi Institute of Technology (CBIT), Hyderabad

## Project Status

Completed computational analysis of paired breast tumour and adjacent normal tissue transcriptomic data, including differential gene-expression analysis and functional enrichment.

The project is an exploratory computational research study. Independent validation and further biological investigation would be required to establish the generalizability and functional significance of the findings.

## References and Data Sources

- NCBI Gene Expression Omnibus – GSE227679.
- PyDESeq2 documentation and methodology.
- g:Profiler functional enrichment platform.
- Gene Ontology Consortium.
- Reactome Pathway Database.
- Kyoto Encyclopedia of Genes and Genomes (KEGG).

Additional references and dataset provenance are documented in the repository's `references.md` and `data_provenance.md` files.


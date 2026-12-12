# Comparative transcriptomic analysis of breast tumour and adjacent-normal tissue

## Project overview
This project analyses paired bulk RNA-seq count data from GEO series **GSE227679** to compare breast tumour tissue with matched adjacent-normal tissue. The analysis is exploratory and focuses on differential expression and functional over-representation.

## Dataset and statistical design
- GEO accession: [GSE227679](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE227679)
- Samples: **44** (22 tumour and 22 adjacent-normal samples)
- Matched patients: **22**
- Model: `~ patient_id + tissue_type`
- Contrast: tumour vs matched adjacent-normal tissue
- Low-count filter: `count >= 10 in at least 4 samples`
- Multiple-testing threshold: Benjamini–Hochberg FDR < 0.05

The patient blocking term accounts for the paired sampling structure. It does not remove every possible source of confounding, and the model should be interpreted in the context of the dataset's sample metadata and preprocessing.

## Differential-expression findings
Of **28,220** genes tested:
- **5,216** met FDR < 0.05.
- **2,189** were higher in tumour.
- **3,027** were lower in tumour.
- **2,638** met both FDR < 0.05 and |log2 fold change| ≥ 1.

The number of FDR-significant genes is substantial relative to the tested set. Statistical significance alone should therefore not be equated with biological importance. Effect size, gene-level evidence, sample quality, cell composition, and independent replication all matter. The |log2FC| ≥ 1 subset is a descriptive effect-size filter, not an independent validation.

## Functional enrichment
Over-representation analysis was performed separately for the tumour-upregulated and tumour-downregulated gene sets using g:Profiler with GO Biological Process (GO:BP), Reactome, and KEGG. The tested-gene background was used.

| Direction | Submitted | Recognised by g:Profiler | Significant terms (FDR < 0.05) |
|---|---:|---:|---:|
| Tumour-upregulated | 2,189 | 2,178 | 2,593 |
| Tumour-downregulated | 3,027 | 2,981 | 1,872 |

The complete enrichment outputs and pathway-to-gene intersections are retained in `biological_interpretation/`. The curated top-term tables are convenience views generated using the documented filters in `CURATION_NOTES.md`; they do not replace the full results. Enrichment terms overlap and are not independent discoveries. A pathway label is a statistical annotation of shared genes, not proof that the pathway is activated, inhibited, causal, or specific to breast cancer.

## Figures and quality-control outputs
The `figures/` folder contains the exported MA plot, volcano plot, PCA plot, and top-differential-expression heatmap. `results/sample_qc.csv` and `results/pca_coordinates.csv` provide supporting sample-level outputs. Interpret PCA and heatmap patterns alongside sample metadata; visual separation is not a substitute for formal validation.

## Interpretation boundaries and limitations
1. **Adjacent-normal is not healthy-donor tissue.** It may contain field effects and differs from tumour tissue in more than malignant status.
2. **Bulk RNA-seq is composition-sensitive.** Differences can reflect changes in cell populations (for example, stromal or immune content) as well as expression changes within cells.
3. **Small paired cohort.** The analysis includes 22 patient pairs, limiting generalisability and power for subgroup analyses.
4. **Exploratory enrichment.** Broad and overlapping gene sets can produce many significant terms. Individual terms require inspection of the contributing genes and pathway definitions.
5. **No independent validation.** No separate cohort, qPCR validation, functional experiment, or prospective clinical assessment is included.
6. **No clinical claim.** These results do not establish diagnostic biomarkers, prognostic markers, therapeutic targets, or clinical utility.

## Reproducibility and provenance
The downloaded GEO supplementary tables are processed featureCounts gene-count summaries, not raw FASTQ reads. Ensembl version suffixes were removed only for g:Profiler submissions; the intersection exports map results back to the original versioned IDs. The archive records that pathway intersection counts were checked against g:Profiler's `intersection_size`.

See `DATA_PROVENANCE.txt`, `references.md`, the complete CSV exports, and the analysis notebook used to generate the outputs. **The executed Colab notebook was not included in the uploaded results ZIP**, so add your downloaded executed `.ipynb` to the repository before publishing if you want the repository to be fully rerunnable from the notebook.

## Suggested next validation steps
- Independently rerun the notebook from a clean runtime and confirm that the output tables and figures are regenerated.
- Review the most relevant pathway gene intersections rather than relying on pathway names alone.
- Validate selected gene-level findings in an independent breast-tissue cohort with compatible sample annotations.
- If making biological claims, consult domain literature and distinguish tumour-cell-intrinsic changes from tissue-composition effects.


**Large enrichment tables:** the complete g:Profiler exports are gzip-compressed (`.csv.gz`) to make GitHub browser uploads more reliable. They remain full, unabridged tables.

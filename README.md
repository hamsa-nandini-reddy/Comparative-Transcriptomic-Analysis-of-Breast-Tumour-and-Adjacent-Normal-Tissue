# Paired breast tumour / adjacent-normal transcriptomic analysis

Exploratory paired bulk RNA-seq analysis of GEO dataset **GSE227679**.

## Main question
Which genes and gene-set annotations differ between breast tumour tissue and matched adjacent-normal tissue in this 22-patient paired cohort?

## Analysis
- Paired differential expression with patient blocking: `~ patient_id + tissue_type`
- Contrast: tumour vs matched adjacent-normal tissue
- Multiple-testing correction: FDR < 0.05
- Functional over-representation: g:Profiler (GO:BP, Reactome, KEGG)
- Background: tested genes

## Main outputs
- `research_summary.md` — methods, numerical results, cautious interpretation, limitations
- `references.md` — dataset and software references
- `DATA_PROVENANCE.txt` — source and processing details
- `results/` — differential-expression tables, sample QC, PCA coordinates
- `figures/` — MA plot, volcano plot, PCA, top-gene heatmap
- `biological_interpretation/` — complete enrichment outputs, gene intersections, and curated top-term views

## Important limitations
This is an exploratory analysis of 22 matched pairs. Adjacent-normal tissue is not equivalent to healthy-donor tissue; bulk RNA-seq is affected by cell composition; enrichment is associative and overlapping; and there is no independent validation or clinical utility assessment. Do not describe these results as validated biomarkers, causal mechanisms, or therapeutic targets.

## Reproducibility
The source data are processed featureCounts gene-count tables from GEO supplementary files, not raw FASTQ reads. The executed Colab notebook was not present in the results archive used to assemble this repository. Add the executed `.ipynb` and record the runtime package versions before describing the repository as independently rerun end-to-end.

## Data source
NCBI GEO: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE227679

See `research_summary.md` and `DATA_PROVENANCE.txt` for details.


**Large enrichment tables:** the complete g:Profiler exports are gzip-compressed (`.csv.gz`) to make GitHub browser uploads more reliable. They remain full, unabridged tables.

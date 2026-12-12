# References and data provenance

1. NCBI Gene Expression Omnibus. GSE227679 — SAGES: Structural Analysis of Gene and Protein Expression Signatures Reveal Dynamic Expression of Disordered Proteins in Breast Cancer and Tissue. https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE227679
2. Love MI, Huber W, Anders S. (2014). Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. Genome Biology 15, 550. https://doi.org/10.1186/s13059-014-0550-8
3. g:Profiler API documentation. https://biit.cs.ut.ee/gprofiler/page/apis — includes definitions of query_size, intersections and the exact genes_metadata/query/ensgs ordering used in this notebook.
4. PyDESeq2 documentation. https://pydeseq2.readthedocs.io/

Dataset processing note: GEO reports that the sample-level supplementary tables contain raw gene counts summarised using featureCounts, with the reference assembly GRCh38/hg38. The notebook downloads these processed count tables from the GEO supplementary archive.

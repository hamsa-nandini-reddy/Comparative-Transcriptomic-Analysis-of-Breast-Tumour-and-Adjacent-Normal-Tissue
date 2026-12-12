# Curated enrichment tables — selection notes

These files are reader-friendly views of the original g:Profiler results, not new statistical analyses.

Selection rule applied separately to tumour-upregulated and tumour-downregulated results:
- retain terms with term_size between 20 and 1,500 inclusive;
- retain terms with at least 10 intersecting query genes;
- remove root terms and a short, explicitly listed set of very broad ontology labels;
- sort by raw g:Profiler p-value within each source and retain up to 10 terms per source (GO:BP, Reactome, KEGG).

The original complete enrichment tables remain unchanged alongside these curated tables. The filter does not establish biological importance, independence, causality, or breast-cancer specificity. Related pathway terms can share many genes. KEGG disease/infection-labelled terms can arise from shared genes and should not be interpreted as evidence of those diseases in the samples. Review gene intersections and the source database definitions before discussing any individual pathway.

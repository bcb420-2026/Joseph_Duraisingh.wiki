## Explain the reasons for using each of the above parameters:
This version of the Bader lab gene set was chosen to minimize the amount of unnecessary noise and uncertain pathways while keeping the core go genesets.
Maximum Geneset size of 200 was chosen to limit it to more specific and less general pathways.
Minimum geneset size 15 was chosen for the opposite reason, to limit hyper specific pathways that are usually noise of random genes.
Overall these allow for a geneset that is the most biologically relevant to be derivable from the differential expression.

## What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:
- What is its pvalue, ES, NES and FDR associated with it.
- How many genes in its leading edge?
- What is the top gene associated with this geneset.

For Mesenchymal sub type the top pathway was HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION. The statistics are p-val 0.00, ES 0.86, NES 2.88, FDR 0.00. There were 152 genes in this set with 56% of them being in the leading edge (85 genes). The gene that contributed the most to this score was FBN1 as it had the highest rank score. Since this pathway is about transitioning to the mesenchymal state, this makes a lot of sense in the context of the cell type.

For immunoreactive subtype the top geneset was HALLMARK_INTERFERON_ALPHA_RESPONSE. The statistics are p-val 0.00, ES -0.85, NES 2.55, FDR 0.00. There are 82 genes in this set with 72% of them being in the leading edge (59 genes). The gene that contributed the most to this score was GBP4 as it had the lowest rank score. Since this is an antiviral pathway, this result is biologically consistent.

Overall there was clear connection between the cell types and top hits in the gsea!!

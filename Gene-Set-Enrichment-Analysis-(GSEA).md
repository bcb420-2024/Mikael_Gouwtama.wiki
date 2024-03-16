# Practice using GSEA

We are given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes (mesenchymal genes have positive scores, immunoreactive have negative scores). The data can be obtained [here](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)

With that ranked list, we'll perform a GSEA pre-ranked analysis using the following parameters:

* Genesets from the [baderlab geneset](https://download.baderlab.org/EM_Genesets/March_01_2021/Human/symbol/) collection from March 1, 2021, containing GO biological process, no IEA and pathways. 
> * The baderlab geneset is chosen as it is compiled and updated monthly. It consists of genesets from Gene Ontology (released monthly), pathway databases (Humancyc, Msigdb, NCI_Nature, Netpath, Panther, Reactome, and Wikipathways), Human phenotype, drugbank, miRS, and transcriptome genesets.
> * With an extensive collection of genesets and regular updates, their genesets are robust.
> * We initially chose the GO genesets with no IEA (inferred from electronic annotation), as we'll try with a stronger set of annotations to start

* Maximum geneset size of 200
> * This maximum threshold is chosen to ensure we get a smaller but meaningful result. Larger gene sets might be too general or broadly defined, leading to less specific insights into the biological processes or pathways differentiating between the two cancer subtypes.

* Minimum geneset size of 15
> * This minimum size is chosen so that the gene sets are not too narrowly defined, which might make them too specific to certain conditions or biological contexts, reducing the generalizability of the findings. We believe that 15 genes are sufficient to ensure that the sets are sufficiently broad to be relevant to the biological processes being studied while still being specific enough to provide meaningful insights.
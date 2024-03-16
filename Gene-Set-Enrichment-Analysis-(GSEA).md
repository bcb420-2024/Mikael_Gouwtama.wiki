# Practice using GSEA

We are given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes (mesenchymal genes have positive scores, immunoreactive have negative scores). The data can be obtained [here](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)

## Parameters

With that ranked list, we'll perform a GSEA pre-ranked analysis using the following parameters:

* Genesets from the [baderlab geneset](https://download.baderlab.org/EM_Genesets/March_01_2021/Human/symbol/) collection from March 1, 2021, containing GO biological process, no IEA and pathways. 
> * The baderlab geneset is chosen as it is compiled and updated monthly. It consists of genesets from Gene Ontology (released monthly), pathway databases (Humancyc, Msigdb, NCI_Nature, Netpath, Panther, Reactome, and Wikipathways), Human phenotype, drugbank, miRS, and transcriptome genesets.
> * With an extensive collection of genesets and regular updates, their genesets are robust.
> * We initially chose the GO genesets with no IEA (inferred from electronic annotation), as we'll try with a stronger set of annotations to start

* Maximum geneset size of 200
> * This maximum threshold is chosen to ensure we get a smaller but meaningful result. Larger gene sets might be too general or broadly defined, leading to less specific insights into the biological processes or pathways differentiating between the two cancer subtypes.

* Minimum geneset size of 15
> * This minimum size is chosen so that the gene sets are not too narrowly defined, which might make them too specific to certain conditions or biological contexts, reducing the generalizability of the findings. 15 genes are sufficient to ensure that the sets are sufficiently broad to be relevant while still being specific enough to provide meaningful insights.

* Gene set number of permutations of 2000
> * Gene set permutation in GSEA is done to create a null distribution for the enrichment score (ES). Having this null distribution will aid in calculating the p-value in estimating the significance of an observed ES, ensuring the observed findings are not by chance.
> * Here, 2000 is the number of times that the gene sets will be randomized in order to create a null distribution to calculate the FDR.

Here are what the parameters look like in GSEA
<img width="993" alt="Screenshot 2024-03-16 at 5 49 55 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/7e4ec8e5-1efc-4176-96d7-e00d22ebbda9">



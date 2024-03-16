# Practice using GSEA
We are given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes (mesenchymal genes have positive scores, immunoreactive have negative scores). The data can be obtained [here.](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)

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

## Mesenchymal Subtype
The mesenchymal subtype is the one with the positive scores. Below is the snapshot of the results from the mesenchymal subtype analysis from GSEA:

<img width="730" alt="Screenshot 2024-03-16 at 5 52 07 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/1db17835-569c-47f4-90e8-c4b58fa55a7e">

From the figure above, we can see that of the 5416 genes, 3063 are upregulated in this phenotype. The gene sets that pass the FDR threshold of 25%, and P-values are also listed in the picture above.

### Top gene set returned
The top gene set returned from the mesenchymal subtype is the "Hallmark epithelial to mesenchymal transition." 

Here is the GSEA summary table:

<img width="1056" alt="Screenshot 2024-03-16 at 6 23 17 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/5f48ac7c-6d7c-456f-8363-be6db5eb4553">

Here is the enrichment plot for this gene set:

<img width="1493" alt="Screenshot 2024-03-16 at 6 32 01 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/c6767841-6fee-446b-98a7-288382f67624">


1. What is its pvalue, ES, NES and FDR associated with it.
> * The nominal pvalue is 0.0
> * The enrichment score is 0.8635254
> * The normalized enrichment score is 2.562918
> * The FDR q-value is 0.0

2. How many genes are in its leading edge?
> * There are 82 genes in its leading edge out of the 145 genes in this gene set. This translates to about 57% of the genes. 

3. What is the top gene associated with this geneset?
> * The top gene associated with this geneset is FBN1. This gene provides instructions for making a large protein called fibrillin-1

## Immunoreactive Subtype
The immunoreactive subtype is the one with the negative scores. Below is the snapshot of the results from the immunoreactive subtype analysis from GSEA:

<img width="951" alt="Screenshot 2024-03-16 at 6 33 42 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/cd16bd3b-60a5-4cbc-bef2-2bb4374c8a42">


From the figure above, we can see that of the 5416 genes, 2353 are upregulated in this phenotype. The gene sets that pass the FDR threshold of 25%, and P-values are also listed in the picture above.

### Top gene set returned
The top gene set returned from the mesenchymal subtype is the "Hallmark interferon alpha response." 

Here is the GSEA summary table:

<img width="953" alt="Screenshot 2024-03-16 at 6 35 39 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/e9c99990-5fa0-4c03-b47f-1efdcea86453">

Here is the enrichment plot for this gene set:

<img width="1489" alt="Screenshot 2024-03-16 at 6 36 05 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/f16fcf6e-7124-46de-b845-5e52abb5df76">


1. What is its pvalue, ES, NES and FDR associated with it.
> * The nominal pvalue is 0.0
> * The enrichment score is -0.85694104
> * The normalized enrichment score is -2.931366
> * The FDR q-value is 0.0

2. How many genes are in its leading edge?
> * There are 58 genes in its leading edge out of the 79 genes in this gene set. This translates to about 73% of the genes. 

3. What is the top gene associated with this geneset?
> * The top gene associated with this geneset is GBP4. This gene codes for the Guanylate Binding Protein 4, which are induced by interferon and hydrolyze GTP to both GDP and GMP
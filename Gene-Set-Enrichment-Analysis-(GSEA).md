# Practice using GSEA
We are given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes (mesenchymal genes have positive scores, immunoreactive have negative scores). With that ranked list, we'll perform a GSEA pre-ranked analysis using the following parameters:
* Genesets from the [baderlab geneset](https://download.baderlab.org/EM_Genesets/March_01_2021/Human/symbol/) collection from March 1, 2021, containing GO biological process, no IEA and pathways. 
> * The baderlab geneset is chosen as it is compiled on a monthly basis. Hence, updated on a monthly basis. It consists genesets from Gene Ontology (released monthly), pathway databases (Humancyc, Msigdb, NCI_Nature, Netpath, Panther, Reactome, and Wikipathways), Human phenotype, drugbank, miRS, and transcriptome genesets.
> * With an extensive collection of genesets and regular updates, their genesets are robust.
> * We initially chose the GO genesets with no IEA (inferred from electronic annotation) as we'll try with a stronger set of annotation to start

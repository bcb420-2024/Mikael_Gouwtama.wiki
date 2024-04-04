# Paper Information

**Count-based differential expression analysis of RNA sequencing data using R and Bioconductor**

*By: Simon Anders, Davis J McCarthy, Yunshun Chen, Michal Okoniewski, Gordon K Smyth, Wolfgang Huber & Mark D Robinson*

# Overview and Thoughts

In this paper, the author provides a guide to performing count-based differential expression analysis of RNA sequencing data using the Bioconductor package in R, focusing on the DESeq and edgeR packages. Differential expression analysis is performed to identify genes whose expression levels change across different conditions, like treatments or diseases. Hence, through this method, we are profiling at a transcription level.

The authors cover the workflow from the initial quality assessment of sequence data through to the statistical analysis needed to identify differentially expressed genes. This also includes read counting, accounting for biological variability, quality control like addressing batch effects, and statistical modelling. 

Here is a brief overview of the protocol they include in step-wise format, from reading sequences to feature counting to discovering differentially expressed genes. You can also see that they emphasize quality control throughout the steps. This figure is obtained directly from the paper.

<img width="603" alt="Screenshot 2024-04-03 at 10 21 19 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/a4d5b83f-cddd-4068-8511-0d954cf3f3e8">

_Figure 1 Count-based differential expression pipeline for RNA-seq data using edgeR and/or DESeq. Many steps are common to both tools, whereas the specific commands are different (Step 14). Steps within the edgeR or DESeq differential analysis can follow two paths, depending on whether the experimental design is simple or complex. Alternative entry points to the protocol are shown in orange boxes._

The protocol is also flexible, allowing for various experimental designs and accommodating simple and complex scenarios. It also uses negative binomial models, which have been shown to be a good fit for RNA-seq data and are flexible enough to account for biological variability. Thus, it can handle overdispersion in count data.

The two Bioconductor packages, DESeq and EdgeR, aim to address the same problem but have different characteristics and methodologies. The authors mentioned that they differ in normalization and dispersion estimation approaches. EdgeR aligns with the limma package's workflow and employs trimmed mean values, while DESeq uses a relative log expression method and chooses the higher dispersion estimate between individual and trend. These differences make DESeq more conservative, with edgeR being more sensitive to outliers. However, comparative analyses suggest that neither package consistently outperforms the other, making the choice between them context-dependent.

This paper describes the assignments we are performing in this course. Throughout my assignment, I used the EdgeR approach! 



# Paper Information:
**Selecting between-sample RNA-Seq normalization methods from the perspective of their assumptions**

*By: Ciaran Evans, Johanna Hardin, and Daniel M. Stoebel*

# Overview and Thoughts:
In this paper, the author discusses the different normalization methods for RNA-seq data and emphasizes the importance of understanding each methodological assumption to interpret the data accurately. They also mention about how we should choose a normalization method that aligns with the specific condition of the biological experiments that is being performed.

Here are some of the methods they discussed that I found interesting:
1. Fragments per kilobase million (FPKM)/Reads per kilobase million (RPKM): These methods are categorized into normalization by library size and assume that the total mRNA per cell is constant across samples. However, the assumption can be violated when a few highly expressed genes that dominates the read counts, affecting the mRNA levels obtained. I have previously used this in my MGY441 course and learned that it normalizes both gene length and library size. 

2. DESeq and TMM (trimmed means of M-Value): These methods normalize based on the distribution of read counts. They have been shown to perform well in detecting differentially expressed genes and controlling false positives. However, it assumes that the majority of genes are not differentially expressed and that the expression levels across samples are balanced. The TMM method is the normalization method that I used in Assignment 1, and it seems to work with the dataset of my chosen study.

Overall, the author's note that no single method is universally superior is interesting. They continue to assert that the choice should be based on thoroughly understanding the method's assumption and relating it to the experimental context. For instance, I remember also learning about how if we are comparing the same gene from different samples, normalizing for the gene length is less important compared to normalizing for the read depth.
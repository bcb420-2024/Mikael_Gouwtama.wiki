# Paper Information

**EdgeR 4.0: powerful differential analysis of sequencing data with expanded functionality and improved support for small counts and larger datasets**

*By: Yunshun Chen, Lizhong Chen, Aaron T. L. Lun, Pedro L. Baldoni and Gordon K. Smyth*

# Overview and Insights

In this paper, the authors introduce a new version of edgeR, version 4, which was updated recently in January 2024. This marks a significant 
update to this package. As previously described in the [R and Bioconductor ‐ EdgeR and DESeq paper](https://github.com/bcb420-2024/Mikael_Gouwtama/wiki/R-and-Bioconductor-%E2%80%90-EdgeR-and-DESeq), EdgeR is a popular tool for differential expression analysis of sequencing data, like RNA-seq. 

The update has major improvements in certain application areas, including infrastructure improvements like support for fractional counts, C++ implementation of model fitting, and a new statistical treatment of the quasi-likelihood pipeline that enhances accuracy for small counts. This new version also introduces functionalities for differential methylation analysis to facilitate epigenetic studies, differential transcript expression, and pathway analysis. The update also improved edgeR's efficiency in handling small counts and large datasets, ensuring more reliable inference when replicates are limited.

I think this version of edgeR is what we used throughout our assignment from the Docker that Prof. Isserlin has created. Having the ability to analyze smaller counts better is very beneficial. This is especially true when the counts are obtained using tools like RSEM, kallisto, and Salmon, which produce fractional transcript counts. Having the ability to keep those fractional counts without rounding can improve the accuracy of the analysis. This is particularly relevant for lowly expressed genes where even small differences in count estimation can impact the analysis outcome.

While this updated version is amazing, I would have liked to see any limitations that still persist or may arise from having this update, which the authors did not really discuss. Although, it is understandable as the update is still very recent. Thus, I look forward what the next version update will focus on!
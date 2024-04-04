# Paper Information

**EdgeR 4.0: powerful differential analysis of sequencing data with expanded functionality and improved support for small counts and larger datasets**

*By: Yunshun Chen, Lizhong Chen, Aaron T. L. Lun, Pedro L. Baldoni and Gordon K. Smyth*

# Overview and Insights

In this paper, the authors introduce a new version of edgeR, version 4, which was updated recently in January 2024. This marks a significant 
update to this package. As previously described in the [R and Bioconductor ‐ EdgeR and DESeq paper](https://github.com/bcb420-2024/Mikael_Gouwtama/wiki/R-and-Bioconductor-%E2%80%90-EdgeR-and-DESeq), EdgeR is a popular tool for differential expression analysis of sequencing data, like RNA-seq. 

The update has major improvements in certain application areas, including infrastructure improvements like support for fractional counts, C++ implementation of model fitting, and a new statistical treatment of the quasi-likelihood pipeline that enhances accuracy for small counts. 

Additionally, edgeR 4.0 introduces functionalities for differential methylation analysis, differential transcript expression, and pathway analysis. These updates aim to improve edgeR's efficiency in handling small counts and large datasets, ensuring more reliable inference when replicates are limited.
# Paper Information
**Title: A scaling normalization method for differential expression analysis of RNA-seq data**

*By Mark D Robinson, Alicia Oshlack*

# Overview and thoughts
In this paper, the authors developed the Trimmed Mean of M-values (TMM) normalization method. They initially created this method to propose a solution to the issue of biases in RNA-seq data caused by differences in RNA composition between samples, which previous standard normalization methods failed to address. Consequently, this compositional bias can lead to inaccurate results and the detection of differentially expressed genes. In other words, they believe that normalization is crucial in RNA-seq data analysis, especially to remove systematic technical effects and ensure that between-sample RNA level comparisons are accurate. They also highlighted that the proportion of reads for a gene depends not only on its expression level and length but also on the RNA composition of the sample. Hence, there is a need for between-sample normalization.

The TMM method they developed provides a more accurate expression comparison by adjusting for the varying RNA production levels. They showed that TMM effectively normalizes data by estimating scale factors that account for these differences, which are crucial for accurate differential expression analysis. 

I am curious, however, about how well the TMM method performs when dealing with extremely high levels of differential expression or in datasets with very low or very high sequencing depths, where the assumptions of the method might be challenged. 

I also think that this study provides a great justification of why we used the TMM normalization methods in our A1, especially since I am comparing RNA seq data from different samples (4 samples in 3 different conditions, resulting in 12 samples in total!)
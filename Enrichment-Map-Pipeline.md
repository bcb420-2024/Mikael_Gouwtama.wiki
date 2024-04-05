# Paper Information

**Pathway enrichment analysis and visualization of omics data using G:Profiler, GSEA, Cytoscape and EnrichmentMap**

*By: Jüri Reimand, Ruth Isserlin, Veronique Voisin, Mike Kucera, Christian Tannus-Lopes, Asha Rostamianfar, Lina Wadi, Mona Meyer, Jeff Wong, Changjiang Xu, Daniele Merico and Gary D. Bader*

# Overview and Insights

The article describes a comprehensive protocol for pathway enrichment analysis and visualization of omics data, utilizing tools like G:Profiler, GSEA, Cytoscape, and EnrichmentMap. It outlines a step-by-step method to interpret gene lists from RNA-seq and other genome-sequencing experiments by identifying statistically significant biological pathways. The procedure is divided into several stages, starting from the definition of a gene list using omics data, statistical analysis of pathway enrichment, and the visualization and interpretation of these results. The protocol uses several advanced yet user-friendly software tools, emphasizing their accessibility for researchers who only have basic bioinformatics skills. 

Here is the overview of the protocol obtained directly from the paper:

<img width="592" alt="Screenshot 2024-04-05 at 11 26 18 AM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/c0ed4a4a-e264-4935-975d-5cf797c8525f">

The outlined protocol is exactly what we did throughout our assignments in this course. We first worked through the raw data set from our primary article's experiments. We performed a series of analyses like normalization and differential expression analysis to obtain the list of differentially expressed genes and also rank them to create a ranked file. The former is then sent to G:Profiler to identify the upregulated and downregulated gene sets while the latter is passed to GSEA, also to obtain the gene sets through pathway enrichment analysis. Then, we visualize (in our assignments, we used the GSEA results) using Cytoscape's EnrichmentMap application, creating the network, and finally annotating it using the Auto Annotate app within Cytoscape. 

As a student who's only recently been introduced to bioinformatics and gene expression analysis, I agree that the protocol is accessible and easy to use, exactly like what Reimand et al. discuss in this article. Further integrating my experience, the data set I chose was related to my research project course that I am doing right now, both on Hypertrophic Cardiomyopathy and the cardiac MYBPC3 gene. Performing the analyses as described in the protocol here allows me to perform complex analyses and interpret the data meaningfully. I use the results from our class assignments to give more context to the results from my experiments, which underscores the benefit of such bioinformatic tools. 

It is interesting that the protocol also stresses the importance of using up-to-date software and databases. This topic constantly came up in the previous papers and in bioinformatics in general. That's why we always have to include the software version we use to make our projects reproducible. This also reflects the dynamic nature of genomic research, where data and methodologies are constantly evolving. Their inclusion of detailed instructions for using specific tools and the rationale behind each methodological choice also provides a transparent pathway for researchers to follow, ensuring that they can replicate the analyses reliably and understand the results they obtain. This comprehensive framework is a strong foundation for future advancements in the field.
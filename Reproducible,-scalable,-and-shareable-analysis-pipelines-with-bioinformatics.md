# Paper Information:
**Reproducible, scalable, and shareable analysis pipelines with bioinformatics workflow managers.**

*By: Laura Wratten, Andreas Wilm, and Jonathan Göke*

# Overview and thoughts
The authors greatly explore the significance of workflow managers in enhancing reproducibility, scalability, and shareability in bioinformatics analysis pipelines and the benefit of transformation due to high-throughput technologies requiring scalable and reproducible computational analysis. 

They also talk about some challenges of traditional pipelines involving a series of complex steps, each potentially requiring different computational environments and manual interventions. This can lead to difficulties in reproducing results and sharing methodologies with the broader community.

I find their take on the emphasis on community-curated pipeline initiatives to facilitate complex analyses particularly interesting. They mentioned that such collaborative efforts to develop, maintain, and share bioinformatics pipelines with the scientific community can ensure a robust, reproducible, and accessible pipeline. Thus further streamlining those workflow managers. It can also facilitate complex analysis without requiring each individual to assemble the workflow from scratch.

Relating to this course, I think we are also employing some initiatives to make our work reproducible and accessible. For example, using GitHub to make our pipeline code and associated documentation publicly accessible. In my previous bioinformatics course, we also used a similar open-source repository, GitLab. Our use of Docker and Dockerfile also ensures version control, tracking changes, and maintaining that specific versions of the pipeline can be reproduced. Using Docker also allows me to essentially work in a consistent computational environment regardless of the underlying hardware, ensuring that my analyses are portable and can be easily shared with and executed by others in the community. 
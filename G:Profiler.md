# Practice using G:Profiler

We are given a [list](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) of genes to run into [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) for performing an enrichment analysis.

The parameters used are:
* Data sources: Reactome, Go biological process, and Wiki pathways
* Multiple hypothesis testing - Benjamini hochberg

<img width="575" alt="Screenshot 2024-04-04 at 11 15 42 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/8773340a-a70e-4b38-8f83-9e3c59ce515f">

# Run Query

After running the query, we encountered a few problems where there appeared to be genes with duplicate Ensembl IDs. We select the Ensembl ID with most GO annotations and rerun the query.

<img width="1118" alt="Screenshot 2024-04-04 at 11 17 51 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/aa2c00be-c6f2-46e2-bbf8-a5bbd4b3bcd3">

# Results

Here is the Manhattan plot:

<img width="1127" alt="Screenshot 2024-04-04 at 11 19 21 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/cd413d2f-9ace-4167-b963-ed13b188fdb4">

Here is the overview table for the Manhattan plot:

<img width="1225" alt="Screenshot 2024-04-04 at 11 20 12 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/f15a7257-8cd0-4390-9fdc-5a15a6f2ef22">

# Analysing results

**What is the top term returned in each data source?**

* The top term in the GO Biological Process data source is Immune System Response
* The top term in the Reactome data source is Immune System
* The top term in the WikiPathways data source is Allograph Rejection

**How many genes are in each of the above genesets returned?**

* There are 2776 genes in the GOBP Immune System Response geneset
* There are 2052 genes in the Reactome Immune System geneset
* There are 88 genes in the WikiPathways Allograph Rejection geneset

**How many genes from our query are found in the above genesets?**

* 290 genes from our query are found in the GOBP Immune System Response geneset
* 222 genes from our query are found in the Reactome Immune System geneset
* 32 genes from our query are found in the WikiPathways Allograph Rejection geneset

Here is an image for the above answers from G:Profiler (Looking under the stats column, it displays the gene set size (T), the size of our gene list (Q), the number of genes that overlap between our gene list and the tested gene-set (TnQ) as well as the number of genes in the background (U)):

* GOBP
<img width="1185" alt="Screenshot 2024-04-04 at 11 31 34 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/f7636fdb-fe77-4bef-a52d-e6eeaf3aeac2">

* Reactome
<img width="1181" alt="Screenshot 2024-04-04 at 11 32 06 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/7cc0c7f3-27f9-4bbc-9be1-1558bb547ce0">

* WikiPathways
<img width="1188" alt="Screenshot 2024-04-04 at 11 32 25 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/7f73cf44-9668-4dab-9087-1b7dfa1548a3">

**Change G:Profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**

Yes, it changes the top terms for the GO Biological Process and Reactome, but it doesn't change for the WikiPathways. Now, the top gene set from the GOBP data source is ```antigen processing and presentation``` and the top gene set from the Reactome data source is ```Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell``` 

<img width="1045" alt="Screenshot 2024-04-05 at 12 02 53 AM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/b842b9db-dcd7-44e3-ad91-0fdffbf9f941">

<img width="1045" alt="Screenshot 2024-04-05 at 12 03 17 AM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/8a76b76d-1a3c-4740-80d8-20705baeecea">

In the GOBP data source ```antigen processing and presentation```, there are 115 genes, and in the Reactome ```Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell``` gene set, there are 181 genes.

**Which of the four ovarian cancer expression subtypes do you think this list represents?**

Among the four ovarian cancer expression subtypes, I think the list represents the Immunoreactive subtype. This is because we can see how the top gene sets are associated with the immune response and immune system. In the WikiPathways, the allograph rejection is also related to the immune system as it plays a role immune response in the recipient against the graph during a donor. 

In the smaller term size results, we also obtain gene sets related to the immune response, such as antigen presentation and immune regulation interactions.

**Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

I wasn't able to find any terms associated with it with the 5 - 200 term size restriction.



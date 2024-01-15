# Overview
Reviewing basic R for the Quiz

## Estimated time to complete 
1 Hour

## Actual time to complete
TBD

# Completed Checklist
- [x] Installed R and Rstudio 
- [x] Experiment with seqinr() function

# Insight notes!
* ```seqinr::words(3, c("A", "G", "C", "U"))``` Generates a three-word vector of all the words from the four AGCU alphabets, some examples are AAA,AGU, ACG, etc.
* ```if (! requireNamespace("seqinr", quietly=TRUE)) { install.packages("seqinr") }``` requireNamespace() is useful because it does not produce an error when a package has not been installed. It simply returns TRUE if successful or FALSE if not. Therefore one can use the following code idiom in R scripts to avoid downloading the package every time the script is called.
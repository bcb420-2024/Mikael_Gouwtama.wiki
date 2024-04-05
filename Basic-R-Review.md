# Overview
Reviewing basic R for the Quiz

## Estimated time to complete 
5 Hours

## Actual time to complete
480 minutes

## Click [here](https://bcb420-2024.github.io/R_basics/) to view the review content


# Completed Checklist
- [x] Completed unit 2: Installed R and Rstudio, experiment with seqinr () function
- [x] Completed unit 3: Completed the R exercise basic setup and work with it
- [x] Completed unit 4: Understand the difference between R scripts and R notebook
- [x] Completed unit 5: using help() to get help in R, stack overflow, etc
- [x] Completed unit 6: Basics of R syntax
- [x] Completed unit 7: R scalars and vectors
- [x] Completed unit 8: Data frames
- [x] Completed unit 9: Lists
- [x] Completed unit 10: Subsetting and filtering R objects
- [x] Completed unit 11: Control structures of R
- [x] Completed unit 12: R functions
- [x] Completed unit 14: R plots
- [x] Completed unit 15: R coding style

# Insight notes!
* ```seqinr::words(3, c("A", "G", "C", "U"))``` Generates a three-word vector of all the words from the four AGCU alphabets, some examples are AAA,AGU, ACG, etc.
* ```if (! requireNamespace("seqinr", quietly=TRUE)) { install.packages("seqinr") }``` requireNamespace() is useful because it does not produce an error when a package has not been installed. It simply returns TRUE if successful or FALSE if not. Therefore one can use the following code idiom in R scripts to avoid downloading the package every time the script is called.
* The apropos("") function is Not case specific.
* Variable names distinguish between upper case and lower case letters.
* Always use || and && in control structures.
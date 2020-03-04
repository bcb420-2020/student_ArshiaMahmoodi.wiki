## Table of Contents
* [Initial Setup](#initial-setup)
    * [Objective](#objective)
    * [Progress](#process)
    * [Conclusion and Outlook](#conclusion-and-outlook)

## Initial Setup
Time estimated: 12 h; taken 12 h; date started: 2020-03-02; date completed: 2020-03-03
## Objective

* Differential Gene Expression
* After initial data preparation in Assignment, now the objective is to further analyze the data using tests of significance for gene expression and assess the varying levels of gene expression

## Process
### Data Processing
* The data was initially processed in Assignment 1. In this experiment, I was observing gene expression in the brains of post mortem patients with Multiple Sclerosis with either high levels or low levels of inflammation. Additionally, there were 10 control samples.
* The data was organized into sub samples, with sub sample 1 containing 10 controls, and sub samples 2 and 3 containing 20 samples each of the 2nd and 3rd condition expressed above. There was data for 22303 genes across all samples with there respective values and P values computed.

### Tests of Significance.  
* I conducted three individual T-Tests in pairwise fashion across the three samples, testing the control against both test conditions as well as the test conditions against each other. In all 3 tests, the results were significant using a P-value of 0.05 indicating that we could reject the null hypothesis and that there was a significant difference between the means of these samples
* One issue I had is knowing that the T-test is not ideal for analyzing data with 3 independent means, but rather it might have been better to conduct a 3 way Anova, or Ancova test. I mentioned this in the assignment however time did not permit conducting this test which may have given more information about how all 3 means relate to each other rather than doing independent T-tests across the conditions.

### Differential Expression

*Following the course notes, I was able to test for differential expression using a couple of different tools such as a heatmap and an MAplot
*Overall I observed both upregulation and downregulation of certain genes in the two test conditions, which coincided with what was expressed in the paperm in that in patients with MS with increased inflammation, we would expect certain associated genes to be upregulated and over epxresed.
*These results were also supported by other papers in the field, that conducted gene profiling tests with other genes in MS patients.

## Conclusion and Outlook
* Completion of assignment 2 and the journal entry
* Conducted gene expression analysis on my previously prepared data set from assignment 1. 
* Overall worked with R further using tests of significance, annotation tools and visualization functions.
## Table of Contents
* [Initial Setup](#initial-setup)
    * [Objective](#objective)
    * [Progress](#process)
    * [Conclusion and Outlook](#conclusion-and-outlook)

## Initial Setup
Time estimated: 12 h; taken 12 h; date started: 2020-04-02; date completed: 2020-04-03
## Objective

* Data set Pathway and Network Analysis
* After initial data preparation in Assignment 1, and thresholded analysis in Assignment 2 now the objective is to further analyze the data using non-threshholded analysis and conducting further interpretation of the data and its significance.

## Process
### Data Processing
* The data was initially processed in Assignment 1. In this experiment, I was observing gene expression in the brains of post mortem patients with Multiple Sclerosis with either high levels or low levels of inflammation. Additionally, there were 10 control samples.
* The data was organized into sub samples, with sub sample 1 containing 10 controls, and sub samples 2 and 3 containing 20 samples each of the 2nd and 3rd condition expressed above. There was data for 22303 genes across all samples with there respective values and P values computed.

### Non-thresholded Gene set Enrichment Analysis
 
* In Assignment 2, we produced both a upregulated and downregulated gene list using a threshold method and we will compare that against a non-threshhold method performed here.
* Previously using gprofiler in Assignment 2, now using GSEA 4.0.3 on my own machine to conduct the analysis.
* In order to run GSEA preranked I generated a ranked list, rank.rnk , which is a rank ordered gene list required as input
* Ran into an error which I was not able to resolve, further details are outlined in the assignment notebook.

### Interpretation of data

* The main mechanism disccused in this paper is that the presence of extented subpial grey matter lesions are associated with meningial inflammation. The paper also explores the consequences of the diffusion of certain pro-inflammatory and cytotoxic molecucles which diffuse from the meninges into the grey matter with their gene profiling analysis.
* It was also found that genes involved in tumour necrosis factor signalling are significantly downregulated in multiple sclerosis cases compared to controls.

## Conclusion and Outlook
* Completion of assignment 3 and the journal entry
* Conducted gene expression analysis on my previously prepared data set from assignment 1 and 2 
* Overall worked with R further to conduct non-thresholded gene analysis and interpret the data
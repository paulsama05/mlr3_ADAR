
# mlr3_ADAR

<!-- badges: start -->
<!-- badges: end -->

NOTE: REPOSITORY UNDER CONSTRUCTION; CHECK BACK SOON FOR EXAMPLE SCRIPTS AND OUTPUTS

The `mlr3` R package provides numerous workflows to apply basic machine learning algorithms to your data. 
The workflow in this repo demonstrate how well various `mlr3` models  (k-nearest neighbors, logistic regression, random forest) predict target gene dependency, starting with a published innate immunity gene signature and a target gene of interest (ADAR).


## Background and Starting Data

The Lau et al. paper "KDM5 demethylases suppress R-loop-mediated “viral mimicry” used a curated innate-immunity gene list and large, public expression/dependency data sets to run Gene Set Variation Analysis (GSVA) and subsequently identify candidate target genes, namely "ADAR" (see also Gannon et al. 2018).
While this provides a simple avenue to identifying candidate target genes, the absolute values of the Pearson correlations are relatively low (< 0.4) and are unlikely to efficiently predict target gene dependencies in "new" samples. In other words, these signatures would be poor predictive biomarkers.

Various simple machine learning methods exist that are well-suited to the type and amount of data used in the aforementioned analysis, and the `mlr3` package in R provides a relatively simple framework for employing them.
Using ADAR as a test case, I sought to compare how well several different algorithms perform at using CCLE gene expression data to predict gene dependency.

As in the original "Lau" anaylsis, the core data are from the 2022Q2 "CCLE expression" and "CRISPR gene effect" (DepMap) data sets, which are publicly available through DepMap.org.
Although the expression data set could be used in its entirety (i.e. all genes, all samples), this would be more resource and time intensive. 
As such, the first goal of this workflow is to run the gene signature from "Lau" (provided in the "/inputs/" folder as "gene_signature.csv") through key functions from `GeneSigEnhancer` to generate a compact, target (ADAR)-specific gene signature and then use that signature to subset the expression data set. 

Similarly, the ADAR-specific dependency data could be used as-is to run "regression"-based ML models. However, "classification"-based models are less resource intensive and may help account for noise in dependency scores > -0.5.
Therefore, the dependency scores for ADAR are converted into classes of "dependent" (< -0.5) and "independent" (> -0.5) for the subsequent analyses.

These modified data sets are then used as inputs for 3 core algorithms (k-nearest neighbors, logistic regression, random forest), each with their own variations.

## General Worklow

- Use `GeneSigEnhancer::sigImport()` to load the gene signature (provided in "/inputs/" folder), expression and dependency data sets (DepMap.org) into R.

- Use `GeneSigEnhancer::target2sig()` to create ADAR-specific gene signatures. The top signature is the one that best correlates to ADAR gene dependency.

- Use `GeneSigEnhancer::sigAccuracy()`to calculate how well GSVA predicts ADAR gene dependency from the "top" signature.

- Subset the CCLE expression data set for genes in the "top" signature; keep all unique samples

- Convert ADAR dependency scores to binary classes ("dependent" vs. "independent") and append to the CCLE expression data based on sample/cell line IDs

- Feed the final, modified data frame through `mlr3` functions with appropriate training/testing parameters.

- Compare the efficiency of each machine learning model to the others AND to the original GSVA-based analysis.

## Example results

See the "/outputs/" folder for example files. Where/how these files are generated is detailed below.

## Workflow highlights

Each R script provided in the "/R/" directory encompasses a major step of the workflow:

### 1_Gene_Signature.R

- This script details how to use the `GeneSigEnhancer` package to use an input gene signature, expression data, and dependency data to generate a compact, ADAR-specific gene signature

- The output signature is used to subset the CCLE expression data set prior to use for machine learning.

- An analysis is also run to determine how well the signature-correlated GSVA score predicts ADAR gene dependency.

### 2_k-NN.R

- The first ML algorithm run is k-nearest neighbors (k-NN)

- The method is "tuned" to identify the best number , 'k', of "neighbors" to use

- "K-fold" cross-validation is also used to ensure sufficient training is performed

- Entire analysis is run using either the raw data as input or PCA-simplified data

- Outputs....

### 3_log_reg.R

- The second ML algorithm run is "logistic regression""

- More details to follow!

### 4_rndm_frst.R

- The final ML algorithm run is "random forest"

- More details to follow!
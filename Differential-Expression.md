This tutorial takes us through the journey of DE tutorial.

First notable thing was that Kable_head function was having trouble connecting to mart. To resolve this I set the mart location to a clone to allow for more relaiable access.

However rest worked well so here is my experience and understanding with the material.

## Dataset
- GSE233947 was used for this analysis and downloaded from geo. 
- Features read into a dataframe
- Built into usable counts matrix
- Metadata + identifier mapping

All together these steps are designed to transform the available data files into a clean object that is usable in the differential expression analysis.


## Experiment design
- Three cell lines and three treatments = 9 different conditions 

## Processing
- The data underwent qc and filtering to ensure the quality of the data
- Normalization
- MDS plots to explore general expression patterns -> appears that cell line sorts more than treatment type, however both treatment types do filter with each other versus no treatment
- 




## Three methods comparison

The three methods addressed in this tutorial were limma, Edger and DESEQ2

Limma: Raw counts -> log2-cpm with voom -> fits linear model with ebayes

EdgeR: Raw counts -> uses 'contrasts' and estimate dispersions -> glmQLfittest to check for differences in the models

Deseq2: Similar to edger? Though Im guessing using slightly different algorithm 


## Types of plots

- MDS plot: Used to see the overall expression differences between the different samples and conditions.
- Variance plot: Shows the nature of the relationship between expression levels and variance
- Volcano plot: Used to visualize the differential expression results by mapping both the significance level and log fold change of each gene and then showing which genes are beyond a threshold for both.
- Heatmap: Visualizes how significant genes differ in expression across different samples. The heat map is able to display a lot of information to be taken in all at once which is really cool

## Results similarities and differences

[1] " Limma: 2141  Deseq:  2055  Edger:  2295"
[1] "E vs L 310"
[1] "D vs E 460"
[1] "D vs L 516"

This output compares the amount of significant genes detected by each method as well as which genes were different from each list




# project2-p53-analysis
## Does DDB2 respond to p53 loss in lung squamous cell carcinoma?

### Title & Purpose

This code investigates whether DDB2 expression differs between TP53 mutant and wild-type tumours in lung squamous cell carcinoma (LUSC) patients to see whether DDB2 behaves like a p53 target, proliferation gene, or neither. 

### How to run the program

Open 02_p53_analysis.ipynb in Google Colab or VS code and Run all. The first cell downloads the data and imports the necessary libraries. 

### Inputs and outputs

- Input: Cleaned CSV file containing the data:  one row per sample, cancer type, tumour vs normal group, TP53 status and DDB2 expression on log2 scale.

- Outputs: an expression landscape table showing cancer types from high to low median tumour expression, results of two-sided Mann Whitney U test comparisons for tumour vs normal and TP53 mutant vs wild-type including group sizes, medians, difference of medians, and p-value, a box plot showing DDB2 expression on log2 scale for normal tissue, TP53 wild-type tumour, and TP53 mutant tumour, with every sample plotted as dots, a dictionary containing all results from the analyses and a verdict on the effect of TP53 mutation on DDB2.


### Code design

- Using seaborn for the figure: I imported and used seaborn instead of plain matplotlib because sns.boxplot and sns.stripplot are more straightforward and plot directly from the plot_group column and order list I made. Without seaborn I would have to loop over values to be able to plot each sample as a dot. Using seaborn is more efficient and easier to read, and also produces a more visually appealing plot.

- Excluding an outlier sample in the plot: There was one normal sample with a very low log2 value sitting at around -10 on the graph, and it warped the entire figure to the point where it was not readable. I decided to write a code that zooms the y-axis of the plot if a sample falls below the 0.2nd percentile minus 1. This way, the code would work for any gene that might have a very low sample. This outlier sample is not shown on the graph, however, it was not removed and was included in the statistics. 


### Testing

- To test the correctness of my functions I ran the checks on the CDKN1A in BRCA example, and all checks were passed so my functions were able to produce the expected answers. 
- I tried different ways to code for the same output and checked if different methods gave me the same results.
- After writing the code that zooms on the y-axis if there is a significant outlier, I ensured that it does not affect the plot otherwise. I did this by comparing the output plot of CDKN1A in BRCA, which does not have an outlier that warps the plot, both before and after adding the code. 


### Answer

There is no significant difference in DDB2 expression between TP53 mutant and wild-type tumours in lung squamous cell carcinoma (median difference +0.05 on log2 scale, p = 0.67, n = 396 vs 78), therefore the tumours from the patients provide no evidence that DDB2 expression is lowered in response to loss of p53, suggesting that DDB2 is not a p53 target.

# project2-p53-analysis
## Does DDB2 respond to p53 loss in lung squamous cell carcinoma?

### Title & Purpose

This code investigates whether DDB2 expression differs between TP53 mutant and wild-type tumours in lung squamous cell carcinoma (LUSC) patients to see whether DDB2 behaves like a p53 target, proliferation gene, or neither. 

### How to run the program

Open 02_p53_analysis.ipynb in Google Colab or VS code and Run all. The first cell downloads the data and imports the necessary libraries. 

### Inputs and outputs

Input: Cleaned CSV file containing the data:  one row per sample, cancer type, tumour vs normal group, TP53 status and DDB2 expression on log2 scale.

Outputs: an expression landscape table showing cancer types from high to low median tumour expression, results of two-sided Mann Whitney U test comparisons for tumour vs normal and TP53 mutant vs wild-type including group sizes, medians, difference of medians, and p-value, a box plot showing DDB2 expression on log2 scale for normal tissue, TP53 wild-type tumour, and TP53 mutant tumour, with every sample plotted as dots, a dictionary containing all results from the analyses and a verdict on the effect of TP53 mutation on DDB2.


### Code design

### Testing 


### Answer

There is no significant difference in DDB2 expression between TP53 mutant and wild-type lung squamous cell carcinoma (median difference +0.05 on log2 scale, p = 0.67, n = 396 vs 78), therefore the tumours from the patients provide no evidence that DDB2 expression is lowered in response to loss of p53.

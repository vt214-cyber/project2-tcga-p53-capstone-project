# project2-tcga-p53-capstone-project
### Does Your Gene Respond to P53 Loss? ###
## Project Question ##
Does AEN expression change when p53 function is lost in Lung Squamous Cell Carcinoma (LUSC)?
## Gene and Cancer Type ##
- Gene: AEN
- Cancer Type: LUSC
- Username: vt214
## How to Run the Notebooks ##
The project contains three Google Colab notebooks. Open each notebook in Google Colab and run the cells from top to bottom, in the following order:
1. 01_cohort_table.ipynb - Cleans the phenotype data and creates the summary table of the LUSC cohort.
2. 02_p43_analysis.ipynb - Analyses AEN expression and compares norma, tumour, TP53 mutant and TP53 wild type samples/
3. 03_extension.ipynb - Compares AEN expression between TP53 mutant and wild type tumours across 12 cancer types.   
## One Sentence Answer ##
AEN expression is slightly higher in TP53 mutant LUSC tumours with a median difference of +0.042 on the log2 scale (p =0.838), showing no significant evidence that AEN expression responds to TP53 loss in LUSC.

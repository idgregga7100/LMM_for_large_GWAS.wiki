

why this project is necessary and what people need to know to assess this project.

# Context

Current standard GWAS approaches, such as linear/logistic regression (as used in PLINK2), exclude individuals not included in a distinct continental cluster, limiting the application of GWAS in diverse populations. Linear mixed models bypass this problem by jointly modeling all genotypes and not requiring categories or continental clusters. However, LMMs are computationally expensive for large datasets, which may limit their use and feasibility.

The Wheeler lab is interested in expanding their GWAS toolkit to include LMMs to overcome the limitations of standard linear/logistic regression, but the usability and accuracy of LMM tools in the lab remains untested. This project aims to test four LMM tools to determine if each can be utilized in the lab given current computational resources and how each compares to the currently standard PLINK2 results. Ideally, the project will result in the recommendation of a particular tool for use by the lab.

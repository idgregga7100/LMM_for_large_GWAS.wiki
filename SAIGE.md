# Installing SAIGE

*Note: Installation requires root user privileges!*

1. Install dependencies
* R >= 3.6.1, gcc >= 5.4.0, cmake 3.14.1

2. Download SAIGE from the GitHub page
```
src_branch=main
repo_src_url=https://github.com/saigegit/SAIGE
git clone --depth 1 -b $src_branch $repo_src_url
```
3. Install R package dependencies:
```
 Rscript ./SAIGE/extdata/install_packages.R
        
```
4. Install SAIGE R package (to root directory)
```
 R CMD INSTALL SAIGE
```
That should allow the library to load from within R:
```
library(SAIGE)
```
To make SAIGE callable from the command line, add the SAIGE directory to `/usr/local/bin/`. The various scripts can then be called from there, for example:
```
Rscript /usr/local/bin/SAIGE/extdata/step1_fitNULLGLMM.R
```

# Notes on Usage

Citation: Zhou W, Nielsen JB, Fritsche LG, Dey R, Gabrielsen ME, Wolford BN, LeFaive J, VandeHaar P, Gagliano SA, Gifford A, Bastarache LA, Wei WQ, Denny JC, Lin M, Hveem K, Kang HM, Abecasis GR, Willer CJ, Lee S. Efficiently controlling for case-control imbalance and sample relatedness in large-scale genetic association studies. Nat Genet. 2018 Sep;50(9):1335-1341. doi: 10.1038/s41588-018-0184-y. Epub 2018 Aug 13. PMID: 30104761; PMCID: PMC6119127.

SAIGE is an R package that runs GWAS in two separate steps. The first step fits a null generalized linear mixed model (can compute a full GRM or use a precomputed sparse GRM). The second step performs the association test. The developers state it can handle case-control imbalances for binary traits well.

## Parameters

There are many flags to choose from (almost overwhelmingly so) for both steps.

#### Step 1 Parameters
* For **binary traits**, fits a null logistic mixed model (use `--traitType=binary`)
* For **quantitative traits**, fits a null linear mixed model (use `--traitType=quantitative` and `--invNormalize=TRUE`)
* Inputs
    * ~~Sparse GRM files~~ (optional)
    * Genotypes for constructing full GRM (otherwise optional?)
        * Accepts PLINK files using prefix (`--plinkFile=`)
    * Phenotype file
        * specify file `--phenoFile=`
        * specify name of column containing phenotype `--phenoCol=`
        * specify name of column containing sample ids `--sampleIDColinphenoFile=`
* Covariates (in phenotype file)
    * Tool includes covariates as offset by default. List all covariate columns with `--covarColList=` and any that are categorical again with `--qCovarColList=`
    * To deactivate inclusion of covariates, use `--isCovariateOffset=FALSE` which will require more computation time (We went this route.) 
* Output prefix `--outputPrefix=`
* Number of threads `--nThreads=`
* compute an estimate of variance ratio to save time in step 2 with `--IsOverwriteVarianceRatioFile=TRUE`
* many others...

#### Step 1 Output

* model file (.rda) that is input for step 2
* variance ratio file (.varianceRatio.txt) also input into step 2

#### Step 2 Parameters





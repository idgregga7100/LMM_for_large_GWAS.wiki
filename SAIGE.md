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

SAIGE uses saddle point approximation to account for case-control imbalance

* Inputs
    * accepts BGEN, PLINK, VCF, SAV
        * for PLINK input, use `--bedFile=`, `--bimFile=`, `--famFile=`, `--AlleleOrder=` (why separate if step 1 is not?)
    * inputs from step 1
        * full (or sparse) model (.rda) with `--GMMATmodelFile=`
        * variance ratio (.varianceRatio.txt) with `--varianceRatioFile=`
* By default, computes for one chromosome at a time, so genotype file should contain only 1 chromosome. Use `--LOCO=TRUE` (default) and specify `--chrom=`. Highly recommended to avoid proximal contamination...
    * To deactivate and analyze all chromosomes, use `--LOCO=FALSE` (We did!)
* Output specified with `--SAIGEOutputFile=`
* `minMAF=0`
* `minMAC=20`
* Firth's Bias-Reduced Logistic Regression to estimate effect size more accurately
    * `--is_Firth_beta=True` and `--pCutoffforFirth=0.05`
* Option to include more details in output with `--is_output_moreDetails=TRUE`
* And more...

#### Step 2 Outputs

* index for output file (vcf.txt.index) in case an unfinished analysis needs to be continued
* association test results (vcf.txt)
    * CHR
    * POS
    * MarkerID
    * Allele1
    * Allele2
    * AC_Allele2
    * AF_Allele2
    * MissingRate
    * BETA
    * SE
    * Tstat
    * var
    * p.value
    * p.value.NA
    * Is.SPA.converge
    * BETA_c
    * SE_c
    * Tstat_c
    * var_c
    * p.value_c
    * p.value.NA_c
    * AF_caseVec
    * AF_ctrlVec
    * N_caseVec
    * N_ctrlVec
    * N_case_hom
    * N_case_het
    * N_ctrl_hom
    * N_ctrl_het
    * (optional additional details for binary) homN_Allele2_cases, hetN_Allele2_cases, homN_Allele2_ctrls, hetN_Allele2_ctrls





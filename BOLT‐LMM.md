# Installing BOLT-LMM

Note: will not install in the main `LMM_for_large_GWAS` repo, but in its parent folder (one folder up).
Assuming your current directory is `LMM_for large_GWAS`, complete the following steps:
```
cd ..
```
Download the compressed software package. (See http://data.broadinstitute.org/alkesgroup/BOLT-LMM/downloads/ for most up-to-date version, as well as the user manual.)
```
wget https://storage.googleapis.com/broad-alkesgroup-public/BOLT-LMM/downloads/BOLT-LMM_v2.4.1.tar.gz
```

Unpack the BOLT-LMM_v2.4.1.tar.gz file:
```
tar -xzf BOLT-LMM_v2.4.1.tar.gz
```

This creates a directory, `BOLT-LMM_v2.4.1`, that contains the executable. Once inside that directory, it can be called with `./bolt`.

To verify the installation was successful, move into the BOLT-LMM_v2.4.1 directory and access the help menu:
```
cd BOLT-LMM_v2.4.1/
./bolt -h
```

*Rating on installation: 4/5 (Not all necessary steps listed in documentation, but easy enough to figure out. Instructions only included  link and `./bolt` command)*

# Notes on usage

## Overview:
Citation:
Loh P-R, Tucker G, Bulik-Sullivan BK, Vilhjálmsson BJ, Finucane HK, Salem RM, Chasman DI, Ridker PM, Neale BM, Berger B, Patterson N, and Price AL. Efficient Bayesian mixed model analysis increases association power in large cohorts. Nature Genetics, 2015.

From the manual (emphasis added):
> The BOLT-LMM software package currently consists of two main algorithms, the BOLT-LMM algorithm for mixed model association testing, and the BOLT-REML algorithm for variance components analysis (i.e., partitioning of SNP-heritability and estimation of genetic correlations).
> 
> We recommend BOLT-LMM for analyses of human genetic data sets containing ***more than 5,000 samples***. The algorithms used in BOLT-LMM rely on approximations that hold only at large sample sizes and have been tested only in human data sets. For analyses of fewer than 5,000 samples, we recommend the GCTA or GEMMA software.
> 
> We also note that BOLT-LMM association test statistics are ***valid for quantitative traits and for (reasonably) balanced case-control traits***. For unbalanced case-control traits, we recommend the SAIGE software (see section [11](https://alkesgroup.broadinstitute.org/BOLT-LMM/BOLT-LMM_manual.html#x1-5400011) for a full discussion).

## Basic Usage:
To get the basic help menu, run `./bolt -h` and for advanced run `./bolt --helpFull`.

A minimal BOLT-LMM invocation looks like:
```
./bolt --bfile=geno --phenoFile=pheno.txt --phenoCol=phenoName --lmm --LDscoresFile=tables/LDSCORE.1000G_EUR.tab.gz --statsFile=stats.tab
```

Typical memory use equals MN/4 (assuming M and N >10,000), where M is number of SNPs and N is number of individuals.
Runtime typically scales with MN^1.5.

## Parameters:

* multi-threading using the `--numThreads` option
* Automatically compresses/decompresses any .gz in input and output files
* Genotype
    * `--bfile` or `bed/bim/fam`: input in PLINK binary format (bed/bim/fam)
    * `--bfile=prefix` if all 3 files have same prefix
* ~~Reference genetic maps~~??
* ~~Inputing SNPs~~
* ~~X chromosome analysis~~
* Phenotype
    * `--phenoUseFam`: This option tells BOLT-LMM and BOLT-REML to use the last (6th) column of the fam file as the phenotypes. This column must be numeric, so case-control phenotypes should be 1,0 coded and missing values should be indicated with -9.
    * `--phenoFile` and `--phenoCol`: Alternatively, phenotypes may be provided in a separate whitespace-delimited file (specified with --phenoFile) with the first line containing column headers and subsequent lines containing records, one per individual. The first two columns must be FID and IID (the PLINK identifiers of an individual). Any number of columns may follow; the column containing the phenotype to analyze is specified with --phenoCol. Values of -9 and NA are interpreted as missing data. All other values in the column should be numeric. The records in lines following the header line need not be in sorted order and need not match the individuals in the genotype data (i.e., fam file); BOLT-LMM and BOLT-REML will analyze only the individuals in the intersection of the genotype and phenotype files and will output a warning if these sets do not match.
* ~~Covariate data may be specified in a file (`--covarFile`)~~
* Missing data treatment (individuals missing phenotype are ignored, missing genotype replaced with per-SNP averages)

### Specific to association analysis (BOLT-LMM)

BOLT-LMM computes two association statistics, χ2 BOLT-LMM and χ2 BOLT-LMM-inf
1) BOLT-LMM: Association test on residuals from Bayesian modeling using a mixture-of-normals prior on SNP effect sizes. This approach can fit “non-infinitesimal” traits with loci having moderate to large effects, allowing increased association power.
2) BOLT-LMM-inf: Standard (infinitesimal) mixed model association. This statistic approximates the standard approach used by eigendecomposition-based software.

* Mixed model options
    * `--lmm`: Performs default BOLT-LMM analysis, which consists of (1a) estimating heritability parameters, (1b) computing the BOLT-LMM-inf statistic, (2a) estimating Gaussian mixture parameters, and (2b) computing the BOLT-LMM statistic only if an increase in power is expected. If BOLT-LMM determines based on cross-validation that the non-infinitesimal model is likely to yield no increase in power, the BOLT-LMM (Bayesian) mixed model statistic is not computed.
    * `--lmmInfOnly`: Computes only infinitesimal mixed model association statistics (i.e., steps 1a and 1b).
    * `--lmmForceNonInf`: Computes both the BOLT-LMM-inf and BOLT-LMM statistics regardless of whether or not an increase in power is expected from the latter.
* Reference LD scores table needed to calibrate the BOLT-LMM statistic (European appropriate scores in the `tables` subdirectory)
    * `--LDscoresFile=tables/LDSCORE.1000G_EUR.tab.gz`
    * By default, LD scores in the table are matched to SNPs in the PLINK data by rsID. The `--LDscoresMatchBp` option allows matching SNPs by base pair coordinate.
* ~~Standard linear regression~~

## Output:

BOLT-LMM association statistics are output in a tab-delimited` --statsFile` file with the following fields, one line per SNP:

* SNP: rs number or ID string
* CHR: chromosome
* BP: physical (base pair) position
* GENPOS: genetic position either from bim file or interpolated from genetic map
* ALLELE1: first allele in bim file (usually the minor allele), used as the effect allele
* ALLELE0: second allele in bim file, used as the reference allele
* A1FREQ: frequency of first allele
* F_MISS: fraction of individuals with missing genotype at this SNP
* BETA: effect size from BOLT-LMM approximation to infinitesimal mixed model
* SE: standard error of effect size
* P_BOLT_LMM_INF: infinitesimal mixed model association test p-value
* P_BOLT_LMM: non-infinitesimal mixed model association test p-value

Optional additional output. To output chi-square statistics for all association tests (including standard linear regression), set the `--verboseStats` flag.

Estimation of odds ratios

> Because BOLT-LMM still uses a linear model (rather than a logistic model) when analyzing case-control traits, a transformation is required in order to convert SNP effect size estimates (“betas”) on the quantitative scale to traditional odds ratios. A reasonable approximation is:
> 
> log OR = β / (μ * (1 - μ)), where μ = case fraction.
> 
> Standard errors of SNP effect size estimates should also be divided by (μ * (1 - μ)) when applying the above transformation to obtain log odds ratios.
> 
> Alternatively, a more sophisticated transformation is described here: http://cnsgenomics.com/shiny/LMOR/

## Exceptions:

* The tool wants genetic coordinates to prevent proximal contamination. Our .bim files don't contain coordinates (have 0s in column 3). Reference genetic maps are available in the tool, but need the build (e.g. hg17, hg18, hg38). What build is our data? Could then use `--geneticMapFile` flag, without which the program gives a warning.
* By default, the tool is set to allow a maximum of 1000000 SNPs. Our files contain 1656114 SNPs (not an unreasonable number...), which results in an error. To bypass the error, increasing `--maxModelSnps` flag to 2000000, at the expense of computation and potential poor convergence.)
* Like SUGEN, requires a header line in the pheno files, with the first two columns being FID and IID.
* By default looks for rsIDs in bed file for pulling out LD scores. Use flag `--LDscoresMatchBp` in conjunction with `--LDscoresFile` when bim file does not contain rsIDs.

## To do list (if time):

* Add a pipeline to generate LD scores for any plink bed/bim/fam files using genotype files and the LD score tool ldsc.



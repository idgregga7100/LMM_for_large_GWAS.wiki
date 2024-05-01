## Installing PLINK2.0

Note: Test scripts will assume the installation is done in the main `LMM_for_large_GWAS` directory. Assuming your current directory is `LMM_for large_GWAS`, complete the following steps:

#### I. Download PLINK2.0
First, check which available plink2 build would be compatible with your operating system [here](https://www.cog-genomics.org/plink/2.0/). If unsure, you can use the **uname** command with the **-a** flag on your terminal to output all available system information:
```
uname -a
```

Once you've verified the build, you can use the **wget** command to download the desired file while in your desired directory:
```
wget https://s3.amazonaws.com/plink2-assets/alpha5/plink2_linux_x86_64_20240105.zip
```
Note: Replace the link here with your desired download link

#### II. Extract downloaded file
Use the **unzip** command to decompress your downloaded plink file
```
unzip plink2_linux_x86_64_20240302.zip
```
Note: The file name should match your desired file build

#### III. Make plink executable
You can do this by changing the permissions of the PLINK binary
```
chmod +x plink2
```

#### IV. Verify Installation
You can do this by running the following on the command line:
```
./plink2 --version
```

## Notes on Usage
### Overview
PLINK2.0 is a software used for genetic analysis using the raw genotype matrix.
PLINK2.0's `pgen`/`pvar`/`psam` format efficiently stores large-scale genotype datasets. PLINK2.0 also has `pgenlibr` which is an R binding that allows for genotype data reads from a **pgen** file.

#### Convert genetic data into plink format
The following `--make-pgen` command will convert your **vcf** file into `binary_fileset.{pgen,pvar,pasm}`:
```
plink2 --vcf input.vcf --make-pgen --out binary_fileset
```
If needed, you can convert into PLINK1.9 binary format `bed`/`bim`/`fam` with the `--make-bed` command:
```
plink2 --vcf input.vcf --make-bed --out binary_fileset
```

### GWAS with PLINK2.0
#### GWAS of binary/quantitative traits
A standard quantitative or binary GWAS using genotype in `genotype.{pgen,pvar.zst,psam}`, phenotype in `phenotype.phe.gz`, and covariates in `covariates.phe` would look something like this:
```
plink2 \
  --memory 16000 \
  --threads 6 \
  --out out/gwas_sumstats \
  --keep list_of_individuals_to_keep.ph \ 
  --pfile genotype vzs \
  --pheno phenotype.phe.gz \
  --pheno-quantile-normalize \
  --chr 1-22,X,XY,Y,MT \
  --covar covariates.phe \
  --covar-name age sex PC1-PC10 \
  --covar-variance-standardize \
  --extract variants_of_interest.txt \
  --glm skip-invalid-pheno first-fallback hid-covar omit ref
```

### Usability Notes
There is tons of documentation concerning plink2.0, with notes on general usage, standard data input, input filtering, main functions and flags, distributed computation, command-line help, miscellaneous concerns, errors and warnings, output files, order of operations, and developer information. This information can be viewed on PLINK's homepage [here](https://www.cog-genomics.org/plink/2.0/). 

  








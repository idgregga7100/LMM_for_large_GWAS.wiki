## Installing PLINK2.0
#### I. Download PLINK2.0
First, check which available plink2 build would be compatible with your operating system [here](https://www.cog-genomics.org/plink/2.0/). If unsure, you can use the **uname** command with the **-a** flag on your terminal to output all available system information:
```
uname -a
```

Once you've verified the build, you can use the **wget** command to download the desired file while in your desired directory:
```
wget https://s3.amazonaws.com/plink2-assets/plink2_linux_x86_64_20240302.zip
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

## Usage
#### I. Linear and logistic/Firth regression with covariates
```
-- glm ['[zs](https://www.cog-genomics.org/plink/2.0/other#zstd)'] ['[omit-ref](https://www.cog-genomics.org/plink/2.0/assoc#omit_ref)'] [{[sex | no-x-sex](https://www.cog-genomics.org/plink/2.0/assoc#sex)}] ['[log10](https://www.cog-genomics.org/plink/2.0/assoc#log10)'] ['[pheno-ids](https://www.cog-genomics.org/plink/2.0/assoc#pheno_ids)']
      [{[genotypic | hethom | dominant | recessive | hetonly](https://www.cog-genomics.org/plink/2.0/assoc#genotypic)}] ['[interaction](https://www.cog-genomics.org/plink/2.0/assoc#interaction)']
      ['[hide-covar](https://www.cog-genomics.org/plink/2.0/assoc#hide_covar)'] ['[skip-invalid-pheno](https://www.cog-genomics.org/plink/2.0/assoc#skip_invalid_pheno)'] ['[allow-no-covars](https://www.cog-genomics.org/plink/2.0/assoc#allow_no_covars)']
      ['[single-prec-cc](https://www.cog-genomics.org/plink/2.0/assoc#single_prec_cc)'] [{[intercept](https://www.cog-genomics.org/plink/2.0/assoc#hide_covar) | [cc-residualize | firth-residualize](https://www.cog-genomics.org/plink/2.0/assoc#residualize)}]
      [{[no-firth | firth-fallback | firth](https://www.cog-genomics.org/plink/2.0/assoc#no_firth)}] ['[cols=](https://www.cog-genomics.org/plink/2.0/formats#glm_logistic)'<col set desc.>]
      ['[local-covar=](https://www.cog-genomics.org/plink/2.0/assoc#local_covar)'<file>] ['[local-psam=](https://www.cog-genomics.org/plink/2.0/assoc#local_covar)'<file>]
      ['[local-pos-cols=](https://www.cog-genomics.org/plink/2.0/assoc#local_pos_cols)'<key col #s> | '[local-pvar=](https://www.cog-genomics.org/plink/2.0/assoc#local_covar)'<file>] ['[local-haps](https://www.cog-genomics.org/plink/2.0/assoc#local_haps)']
      ['[local-omit-last](https://www.cog-genomics.org/plink/2.0/assoc#local_omit_last)' | '[local-cats=](https://www.cog-genomics.org/plink/2.0/assoc#local_cats)'<cat. ct> | '[local-cats0=](https://www.cog-genomics.org/plink/2.0/assoc#local_cats)'<cat. ct>]
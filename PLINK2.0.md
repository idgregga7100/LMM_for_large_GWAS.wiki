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
#### I. Standard Data Input
##### Plink 2 Binary
```
--pfile <prefix> ['vzs']
--pgen <filename>
pgi <filename>
pvar <filename>
psam <filename>
```
The `--pfile` flag causes the binary fileset **prefix**.pgen + **prefix*.pvar + **prefix**.psam to be referenced, while **--pgen/--pvar--psam** let you name one file at a time. New features supported by these formats include:
* Reliable tracking of REF vs. ALT alleles
* Computationally efficient compression of low-MAF variants and high-LD adjacent variant pairs.
* Phased genotypes
* Dosages
* 
If you want to just convert your data, don't use any other flags besides `--out`:
```
plink2 --vcf my.vcf --out binary_fileset




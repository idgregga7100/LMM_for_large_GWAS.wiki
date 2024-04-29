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


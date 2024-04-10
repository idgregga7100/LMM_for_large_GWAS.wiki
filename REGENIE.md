## Required dependencies: 

GCC and BGEN. GCC is installed on class server, the specific BGEN package linked to by REGENIE doesn't seem to be on the server.
## Installing BGEN: 

copy/pasting commands from their site https://enkre.net/cgi-bin/code/bgen/dir?ci=trunk
```
# get it
wget http://code.enkre.net/bgen/tarball/release/bgen.tgz
#including how i unzipped it, which is not part of their installing documentation
tar -xvzf bgen.tgz
#ended up with a directory called bgen.tgz so gotta fix that
mv bgen.tgz bgen
cd bgen
# compile it
./waf configure
./waf
#and building failed! awesome!
#Build failed
# -> task in 'bgen' failed with exit status 1 (run with -v to display more information)

#so. conda it is
```

## Conda

to circumvent installing bgen. Installing miniconda:
```
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm -rf ~/miniconda3/miniconda.sh
```
```
~/miniconda3/bin/conda init bash
~/miniconda3/bin/conda init zsh
```

Copy/pasted from REGENIE documentation:
```
# create new environment
conda create -n regenie_env -c conda-forge -c bioconda regenie
# load it
conda activate regenie_env
```
Before running REGENIE commands, must load conda env with above activate command

## Usage notes
* needs to be run in two steps, first step fits a whole genome model?, second step performs the association analysis
* cannot activate and deactivate env from inside the run script, which is fine
* had to read a lot of their 'overview' tab to even understand what the two steps do and i'm still not totally sure
* need different flags for binary/cat traits
* takes a RIDICULOUS amount of memory and seemed ot get hung up on the server unless lowmem setting specified
* so --lowmem with --lowmem-prefix flags to keep the memory load reasonable and not clogging up the server. --bsize is how much step 1 splits up the snps to do calculations in blocks. the documentation example code has it set to 100, i increased it to 1000 along with lowmem. for the future, would be helpful to test different bsizes to see how that affects runtime/memory, but for this project that would take too  much time

## Results output:

Column names of results: CHROM GENPOS ID ALLELE0 ALLELE1 A1FREQ N TEST BETA SE CHISQ LOG10P EXTRA
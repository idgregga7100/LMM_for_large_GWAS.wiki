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

# test it
./build/test/unit/test_bgen
./build/apps/bgenix -g example/example.16bits.bgen -list
```

## Conda

if i give up on dependencies (ugh)
```
# create new environment
conda create -n regenie_env -c conda-forge -c bioconda regenie
# load it
conda activate regenie_env
```
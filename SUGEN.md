## Download via:

```
wget https://github.com/dragontaoran/SUGEN/archive/master.zip
```

## Install via:

```
unzip master.zip
```

navigate into the created SUGEN-master directory

```
make
```

Now the SUGEN script can be called at:

```
/home/igregga/SUGEN-master/SUGEN 
```

annoying note! SUGEN doesn't have a --help flag

## Usage notes
* first of all: doesn't take plink. how dare they
* no --help flag. what are we barbarians
* needs a header line in pheno file, so i need to add that. real quick to do using cat from the command line
* makes me type out a formula????? ie trait=covariate1+covariate2+...covariatep. what the heck
* vcf input must be compressed and indexed to their specifications (on their github)
* needs linear or logistic specified
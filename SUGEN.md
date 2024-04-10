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

### ERROR that seems unsurpassable
```
ERROR: Variable 'TRAIT' in the model does not appear on header line of input data file, which has column names: {'FID IID TRAIT'}
ERROR in Parsing arguments: Unable to parse model.
```
as far as i can tell, yes "TRAIT" does appear on the header line of my pheno file. it literally printed the header line and it's there. opened an issue on the sugen github. cannot find available code from papers who used sugen

## Usage notes
* first of all: doesn't take plink. how dare they
* no --help flag. what are we barbarians
* needs a header line in pheno file, so i need to add that. real quick to do using cat from the command line
* makes me type out a formula????? ie trait=covariate1+covariate2+...covariatep. what the heck
* vcf input must be compressed and indexed to their specifications (on their github)
* needs linear or logistic specified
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

This creates a directory, BOLT-LMM_v2.4.1, that contains the executable. Once inside that directory, it can be called with './bolt'.

To verify the installation was successful, move into the BOLT-LMM_v2.4.1 directory and access the help menu:
```
cd BOLT-LMM_v2.4.1/
./bolt -h
```

# Notes on usage


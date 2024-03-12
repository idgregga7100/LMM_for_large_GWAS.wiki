## General approach:
![image](https://github.com/idgregga7100/LMM_for_large_GWAS/assets/57689906/06ccea74-ab00-4800-82f8-0d1221c917cf)
This general outline of the method was provided by Dr. Wheeler. We have broken this process down into three main steps, with details on what will be required:
1. Download + install tool, take notes on usage (flags settings etc), test tool tutorial/test data if available
  * plink2 is our baseline software tool and will not include tutorial test data. will take provided plink2 input
  * test data/tutorials will be important for the four new tools to understand what input formats are supported and what output should look like
  * writing shell scripts to document commands used to run all tools
2. Run with simulated data
  * potentially reformat provided plink2 input files
  * writing shell scripts to document commands used to run all tools
  * record runtime, how many cores used
  * reformat output from all tools to a standard format for ease of running comparison analyses
3. Develop output analysis pipeline
  * will need to include five characteristics as outlined in given general outline
  * calculate accuracy measures eg true positive and false positive rates
  * generate pairwise-beta vs beta plots
  * potentially compare any hits, significance levels
  * create a log file to record/summarize all characteristics
  * compile all our notes on the usability of the tools: user-friendly/intuitive to understand? quality of documentation? other usability factors?

## Tools delegation:
* testing BOLT from command line: Taylor
* testing SAIGE from command line: Taylor
* testing SUGEN from command line: Isadore
* testing REGENIE from command line: Isadore
* baseline PLINK2 from command line: Warwick

We've decided to split up the initial work by tool. Taylor and Isadore will split responsibility of the new tools, and Warwick will work on creating the baseline output with plink2.

## Priority:
1. Installing all tools and getting them working
  * understanding all input requirements
2. Generating baseline plink2 GWAS results
3. Generating GWAS results from new tools
4. Performing comparison analyses: accuracy measurements, plots
5. Creating log script to compile assessment information as generated in output analysis pipeline
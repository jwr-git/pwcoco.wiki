# Introduction

PWCoCo implements conditional analyses from COJO and colocalisation analyses from coloc.abf to allow for unbiased colocalisation evidence. A limitation of the coloc.abf method is the so-called single variant assumption, whereby the loci being assessed for colocalisation evidence must contain, at most, only one causal variant (or signal). PWCoCo allows for this assumption to hold as the conditional analyses will identify and then systematically condition upon each conditionally independent signal within a region. These regions are then assessed for colocalisation evidence using each pairwise combination of conditionally independent signal.

# Input

The reference files must be in Plink format (specified using the --bfile flag). This means a .bed, .bim and .fam file in the same directory with the same name. Including the file ending is not required for PWCoCo to access these.

There are two options and cases for the user as to how they provide their summary statistic files to the program. The --sum_stats flags can take a path to either a folder or a file. Both cases are explained below. In both cases, file endings do not particularly matter (so long as they are readable by PWCoCo) and delimiter also does not particularly matter (PWCoCo will attempt to determine the delimiter between tabs, commas or spaces).

## Case 1 - Few analyses

If only a few analyses are required to be run (< 1000, for example) then it is more efficient to run PWCoCo separately for each of the file pairs (e.g. exposure vs outcome). In that case, using the --sum_stats1 and --sum_stats2 flags to point to the summary statistic files is better, as it allows the user to specify flags which will speed up the reference data loading (e.g. --chr).

## Case 2 - Many analyses - BETA FEATURE

If PWCoCo will be analysing many different datasets (> 1000, for example) then it may be more efficient to point the --sum_stats flags to two separate folder locations (e.g. one folder for exposure data, another for outcome data). In this case, PWCoCo will look for files with the same names and file endings in the two folders and use these as the first and second summary statistic files. If this is done, PWCoCo will load the entire reference panel into memory (and therefore will require a large amount of RAM) to use between analyses.

**This is a beta feature and may still be buggy. Please do not use this feature to run real analyses, and report any bugs you may experience.**

# Output

## .cojo

If the `--out_cond` flag is set, the program will output the conditioned results after the conditional analysis in files ending with .cojo:

|Chr |SNP |bp |refA |freq |b |se |p |n |freq_geno |bC |bC_se |pC |rs12345
|-- |-- |-- |-- |-- |-- |-- |-- |-- |-- |-- |-- |-- |--
| Chromosome | SNP ID | Position | Allele (in ref) | Allele freq (in ref) | Beta | SE | P value | n | Allele freq (in sum stats) | Beta (cond) | SE (cond) | P value (cond) | r2 of SNP in row with conditionally independent SNP in column

The columns freq, b, se and p should be unaltered from the original dataset. The columns postfixed "C" will be post-conditional analysis. The final column will be named after the lead SNP of the association signal and will show the LD (r2) between the column SNP and the row SNP. The lead SNP will also be used in the name of the file to differentiate it from other conditional files from the same dataset.

The file can be differentiated from others based on the SNP in the title name. This is the SNP which was _not_ conditioned upon to generate this dataset. See below for more details. 

## .included

This file contains a list of SNPs included in the analysis from each dataset.

## .coloc

The program by default will output a file with the ending .coloc which contains the results for each of the colocalisation analyses run:

|Dataset1 |Dataset2 |SNP1 |SNP2 |H0 |H1 |H2 |H3 |H4 |log_abf_all
|-- |-- |-- |-- |-- |-- |-- |-- |-- |--
| Name of first dataset | Name of second dataset | SNP from first dataset (see below) | SNP from second dataset (see below) | H0 | H1 | H2 | H3 | H4 | Statistic used for debugging and can be ignored by most users

Each of the hypotheses H0-H4 are the same as in the coloc.abf method. 

SNP1 and SNP2 columns can contain the following entries:
* "unconditioned" - this means that the unconditioned, or marginal, statistics were used. By default, PWCoCo will always use the unconditioned dataset as the initial analysis and also in follow up colocalisation analyses.
* "rsxxx*", e.g. rs15441433* - if the SNP name is followed by a *, this means that only _one_ conditionally independent signal was found and conditioned upon. In this case, the SNP name is the lead SNP which was _conditioned upon_. The region remaining after the conditional analyses might be relatively flat and so results from these analyses should be treated with care.
* "rsxxx" - if the SNP name is not followed by a *, this means this SNP was the lead or sentinel SNP of the conditionally independent signal. Therefore, to isolate this signal, all other SNPs in the region were conditioned upon.
This can be difficult to wrap your head around at first glance, so there are other pages on the Wiki which goes into this in more detail.

**Please note, the .coloc file is _not_ deleted between runs of PWCoCo and new results are appended to the file.**
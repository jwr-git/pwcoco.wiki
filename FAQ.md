# Frequently Asked Questions

## What value should I use for XXX parameter?

Generally, PWCoCo should be fine to be run with the default parameters. In the interest of reproducibility, we strongly advise you to make it clear which parameters you used to generate your results, e.g. "default parameters were used" or "we set the minor allele frequency threshold to 0.01".

## Should I change the `--p_cutoff` parameter(s)?

Sometimes, a signal will not reach genome-wide significance in your dataset and so PWCoCo will not identify and condition upon that signal. We provided a flag which can reduce this threshold for either dataset, which _may_ be beneficial when you are certain that your dataset is simply underpowered. However, reducing this threshold can lead to leniently accepting a lot of spurious signals which may just be noise, and so may bias your results. If you do want to do this, we advise that you look at your dataset closely to ensure that the signal you want to analyse is indeed underpowered and be careful that the threshold is not too lenient to suddenly find five signals in an otherwise "flat" region. 

At the end of the day, it is at your discretion; just because you can change the parameter, doesn't always mean you should!

## Should I change the `--coloc_pp` parameter(s)?

Almost certainly; however, the rationale for this, and how to decide your prior probabilities, could form its own piece of research. A good start is Chris Wallace's paper, "Eliciting priors and relaxing the single causal variant assumption in colocalisation analyses", https://doi.org/10.1371/journal.pgen.1008720.

## My `.coloc` file has duplicated results, what gives?

Results are appended to this file and as such it is not deleted or cleared between runs of PWCoCo. Either make a consideration for this, or use the `--out` flag to generate analysis-specific names.

## What region size should I use for PWCoCo?

This depends on the trait of interest and the noise present in the region. PWCoCo can deal with noisy regions reasonably well, but you may still want to cut out some noise by selecting a smaller window size. Generally, it is common to take a +/- 500Kb window around the lead SNP or gene coding region (for molecular traits). Smaller windows are acceptable, so long as there are enough SNPs in the colocalisation analysis, and you're not cutting out valuable information from nearby signals.

## How many SNPs should be included in the colocalisation analyses?

The more the better, but any less than ~100 and the results become quite dubious.

## What cleaning should I do to my regions before applying PWCoCo?

Beyond basic data cleaning and saving the data in the correct order for PWCoCo, there is no extra cleaning required. For example, do not apply a P value threshold for selection on your region as all SNPs at all P values should be included in the colocalisation analysis.

## I have some strange values in my `.cojo` file, like P values of 2, why?

This is also present in COJO and we have yet to figure out why some SNPs will be output into the `.cojo` file with P values of 2. They can be safely ignored, though, as they will not be used for the colocalisation analyses. We will continue to investigate this.

## Why are there no SNPs in my analysis?

If you are certain that you have provided the data correctly to PWCoCo and the file encoding is correct, etc. then PWCoCo will also compare minor allele frequencies to the reference panel you have provided. If there is a large difference in maf between these samples, then those SNPs will be removed from the analysis (these will be output to a file ending in `.badfreq` if you provide the `--verbose` flag). Ensure your alleles are correctly orientated and encoded so that this doesn't happen.
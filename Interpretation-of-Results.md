# Introduction

The colocalisation results themselves are relatively easy to understand (and remain the same as the coloc.abf method -- we recommend users to read the coloc.abf documentation before using PWCoCo); however, given the large amount of analyses that PWCoCo runs, displaying results for so many analyses in a clear and concise way can be difficult.

# Example data

Data used to generate these results are given in the repo in the `/data/` folder. The eQTL data were obtained from MetaBrain (https://metabrain.nl/) and the multiple sclerosis data from OpenGWAS (https://gwas.mrcieu.ac.uk/datasets/ieu-b-18/, https://doi.org/10.1126/science.aav7188). These results are presented alongside a transcriptome-wide analysis in the PWCoCo paper (coming soon).

Plots were generated using LocusZoom (http://locuszoom.org).

# The Example

_ATP1A4_ is a gene whose PWCoCo results were interesting to discuss a fully worked example of PWCoCo. The results were obtained from the overall transcriptome-wide results generated from the PWCoCo paper. Multiple sclerosis was used as an outcome.

Firstly, it is generally helpful to plot the local regions of both datasets. In this example, we chose a region +/- 500kb around the gene coding region to plot and extract SNPs.

![image](https://user-images.githubusercontent.com/64223802/158593852-6a138932-1bc1-46b5-bb1d-7a839eb005a0.png)
_ATP1A4_ region

![image](https://user-images.githubusercontent.com/64223802/158594070-930e160e-3397-4d30-97c6-515243c54bf6.png)
Corresponding region in the MS dataset.

# Running PWCoCo

PWCoCo was run using default parameters and using a reference panel generated from mothers in the ALSPAC study (N = ~8000). The exact line to run PWCoCo was:
`./pwcoco --bfile ../../../alspac/alspac.mothers --sum_stats1 ../../data/atp1a4_test.out.txt --sum_stats2 ../../data/atp1a4_test.exp.txt --chr 1 --maf 0.01 --out_cond`

PWCoCo will then initialise and output some information which can help debug the programme at early stages. Eventually, it will perform an initial colocalisation step:

![image](https://user-images.githubusercontent.com/64223802/158594690-8cfbf04d-683d-4113-be01-20d357fa3a58.png)

In this example, we have strong evidence of accepting H3 (causal variant for both datasets but not shared), meaning PWCoCo is well-suited to investigate whether there are non-primary signals in the region which colocalise. Looking back on the regional plots, it would appear that there is a signal towards the end of the gene coding region for _ATP1A4_ which might colocalise.

![image](https://user-images.githubusercontent.com/64223802/158595047-88810cad-82d2-4383-9b18-c6230a8e6ae5.png)

Continuing with the analysis, PWCoCo will perform a step-wise conditional and joint analysis to systematically identify conditionally independent signals within the region. For the MS data ("atp1a4_test.out.txt"), there were no signals which PWCoCo found that reached the P value cutoff for a lead or sentinel SNP to be selected for the conditional analysis. PWCoCo will display a warning for this but will continue on with the analysis using the marginal statistics. As for the eQTL data, a total of four conditionally independent signals were found. 

![image](https://user-images.githubusercontent.com/64223802/158595695-ca401d9d-616b-4441-ba58-5f6aa13d89da.png)

Finally, PWCoCo will perform the pairwise colocalisation analyses. As seen in the screen capture, there are now two results which show strong evidence of H4 (colocalisation). It can be helpful to plot these regions post conditional analysis, so if the `--out_cond` flag is provided, PWCoCo will output `.cojo` files which contain these statistics. Plotting the final result (for rs669162) shows how PWCoCo successfully isolated the signal which at face value looks like might colocalise between the two datasets.

![image](https://user-images.githubusercontent.com/64223802/158596450-9a8c4359-4f70-4344-a24d-0b1925540001.png)
Regional plot for signal with lead SNP rs669162.

These results will also be given in a `.coloc` file:

|Dataset1 |Dataset2	|SNP1	|SNP2	|H0	|H1	|H2	|H3	|H4	|log_abf_all
|-- |-- |-- |-- |-- |-- |-- |-- |-- |--
|atp1a4_test.out.txt	|atp1a4_test.exp.txt	|unconditioned	|unconditioned	|2.96636e-14	|1.36776e-12	|0.0211886	|0.976987	|0.00182481	|31.1489
|atp1a4_test.out.txt	|atp1a4_test.exp.txt	|unconditioned	|rs1063125	|3.33743e-20	|0.0214334	|1.52273e-18	|0.977911	|0.000655532	|44.8465
|atp1a4_test.out.txt	|atp1a4_test.exp.txt	|unconditioned	|rs11265334	|1.18129e-11	|0.0132169	|5.38972e-10	|0.602646	|0.384137	|25.1618
|atp1a4_test.out.txt	|atp1a4_test.exp.txt	|unconditioned	|rs617698	|1.36892e-12	|0.00313848	|6.27503e-11	|0.143011	|0.85385	|27.317
|atp1a4_test.out.txt	|atp1a4_test.exp.txt	|unconditioned	|rs669162	|2.6413e-11	|0.00305229	|1.20511e-09	|0.138404	|0.858543	|24.3572

**Note** when a column contains a SNP, this should be read that that SNP was _not_ conditioned upon to generate that colocalisation result. So, when reading the row with rs669162, this shows that rs1063125, rs11265334 and rs617698 were _all_ conditioned upon.
**Note 2** this is not true only when the SNP name has an asterisk, in which case, that SNP was the only conditionally independent SNP found and _was_ conditioned upon. If confused, generate the `.cojo` files using `--out_cond` and plot the region to visualise what has happened.

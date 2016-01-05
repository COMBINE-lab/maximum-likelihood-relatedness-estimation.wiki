Welcome to the maximum-likelihood-relatedness-estimation wiki!

_lcMLkin_ is a C++ program that uses allows users to infer biological relatedness from low coverage 2nd generation sequencing data. It uses information from genotype likelihoods rather than observed genotypes in a maximum likelihood framework in order to estimate the overall coefficient of relatedness as well as individual kinship components between two samples.

The program requires a vcf file containing a set of independent SNPs with GT and GL/PL fields.

Information on how best to set up your data for running the program can be found in the [**Best Practices**] (https://github.com/COMBINE-lab/maximum-likelihood-relatedness-estimation/wiki/Best-Practices) section of the wiki. 
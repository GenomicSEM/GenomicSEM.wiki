**Welcome to the `genomicSEM` wiki!**

`GenomicSEM` is software to estimate a structural equation model on traits, for which you only have access to GWAS summary statistics.

There are two primary types of models in `GenomicSEM`: one that includes the effect of individual SNPs and one that does not include SNP effects. Please see the tutorials for Models with SNP Effects and Models without SNP effects for details on how to run each. Answers to common questions can be found on the FAQs page (which we will launch as soon as we frequently get actual questions). If you are having issues and not finding the answers anywhere on the wiki or FAQs page, we encourage you to post your question on the [google group](https://groups.google.com/forum/#!forum/genomic-sem-users).

**Code Update**: On March 9th, 2020 we discovered and corrected a bug that was introduced to the usermodel function on August 20th, 2019. For some model specifications, the bug had the potential to cause slight changes in point estimates and standard errors due to the sampling covariance (V) matrix not being correctly ordered. This bug did not affect the commonfactor, commonfactorGWAS, or userGWAS functions. All examples on the github wiki, and all examples that we have personally worked with, were not affected by this bug. In most cases, your results are likely to be unchanged. We recommend reinstalling to the most recent update of GenomicSEM, particularly if it was installed or updated between August 20th, 2019 and March 9, 2020.

**Contents of the wiki:**

Learn how to [install](https://github.com/MichelNivard/GenomicSEM/wiki/1.-Installing-GenomicSEM) `GenomicSEM`

Consider some of the [nuances of summary data, and know where to find summary data.](https://github.com/MichelNivard/GenomicSEM/wiki/2.-Important-resources-and-key-information)

Fit SEM models to GWAS summary data [without a SNP](https://github.com/MichelNivard/GenomicSEM/wiki/3.-Models-without-Individual-SNP-effects)

Run a GWAS where the [SNP is included](https://github.com/MichelNivard/GenomicSEM/wiki/4.-Common-Factor-GWAS) in the structural equation model.

Run a GWAS with the SNP effect(s) included in a [user specified SEM](https://github.com/MichelNivard/GenomicSEM/wiki/5.-User-Specified-Models-with-SNP-Effects)

Combine [`GenomicSEM` and `OpenMX`](https://github.com/MichelNivard/GenomicSEM/wiki/6.-GenomicSEM-and-OpenMx)

Get guidance on advanced models on [this page with tutorials](https://github.com/MichelNivard/GenomicSEM/wiki/7.-Tutorials) which showcases and explains specific structural equation models you can fit using `GenomicSEM`


**PGC worldwide lab meeting on genomicSEM**

Click below for a video which provides an introduction to the method/paper:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/ECwQS5UD3YM/0.jpg)](https://www.youtube.com/watch?v=ECwQS5UD3YM?t=3m36s)

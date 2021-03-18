**Welcome to the `genomicSEM` wiki!**

**A recent update to lavaan on March 10th, 2021, which Genomic SEM uses for model estimation, is causing some of the start values used  to throw an error reading: 'ModelQ_Results_WLS not found'. We are working on putting in the patches so this error isn't thrown; in the meantime the prior version of lavaan can be installed using the code directly below:

library(devtools)
install_version("lavaan", version = "0.6.7", repos = "http://cran.us.r-project.org")
require(lavaan)
**

`GenomicSEM` is software to estimate a structural equation model on traits, for which you only have access to GWAS summary statistics.

There are two primary types of models in `GenomicSEM`: one that includes the effect of individual SNPs and one that does not include SNP effects. Please see the tutorials for Models with SNP Effects and Models without SNP effects for details on how to run each. Answers to common questions can be found on the FAQs page (which we will launch as soon as we frequently get actual questions). If you are having issues and not finding the answers anywhere on the wiki or FAQs page, we encourage you to post your question on the [google group](https://groups.google.com/forum/#!forum/genomic-sem-users).

**Introduction of Stratified Genomic SEM**: [Stratified Genomic SEM](https://github.com/MichelNivard/GenomicSEM/wiki/6.-Stratified-Genomic-SEM) can now be used to examine enrichment for any parameter for a model estimating in Genomic SEM.

**Feature update**:  GenomicSEM can now run [HDL](https://t.co/OBHihTb7rE?amp=1) a novel method for estimating heritability and genetic correlation that can in some cases outperform LDSC. See out tutorial [HERE](https://rpubs.com/MichelNivard/640145)

**Code Update**: The most recent code update is dated May 15, 2020. We recommend reinstalling to the most recent update of GenomicSEM. However, please note that changes in Genomic SEM defaults are likely to produce slight changes in results relative to previous versions. For further details, see [version history](https://github.com/MichelNivard/GenomicSEM/wiki/Version-History)

**Contents of the wiki:**

Learn how to [install](https://github.com/MichelNivard/GenomicSEM/wiki/1.-Installing-GenomicSEM) `GenomicSEM`

Consider some of the [nuances of summary data, and know where to find summary data.](https://github.com/MichelNivard/GenomicSEM/wiki/2.-Important-resources-and-key-information)

Fit SEM models to GWAS summary data [without a SNP](https://github.com/MichelNivard/GenomicSEM/wiki/3.-Models-without-Individual-SNP-effects)

Run a GWAS where the [SNP is included](https://github.com/MichelNivard/GenomicSEM/wiki/4.-Common-Factor-GWAS) in the structural equation model.

Run a GWAS with the SNP effect(s) included in a [user specified SEM](https://github.com/MichelNivard/GenomicSEM/wiki/5.-User-Specified-Models-with-SNP-Effects)

Combine [`GenomicSEM` and `OpenMX`](https://github.com/MichelNivard/GenomicSEM/wiki/7.-GenomicSEM-and-OpenMx)

Get guidance on advanced models on [this page with tutorials](https://github.com/MichelNivard/GenomicSEM/wiki/8.-Tutorials) which showcases and explains specific structural equation models you can fit using `GenomicSEM`


**PGC worldwide lab meeting on genomicSEM**

Click below for a video which provides an introduction to the method/paper:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/ECwQS5UD3YM/0.jpg)](https://www.youtube.com/watch?v=ECwQS5UD3YM?t=3m36s)

First, you need to install the devtools package. You can do this from CRAN. launch R and then type

```[r]
install.packages("devtools")
```
Load the `devtools` package.

```[r]
library(devtools)
```

Now your ready to install the latest version of `GenomicSEM`

```[r]
install_github("MichelNivard/GenomicSEM")
```

There’s some extra fanciness that you need to do if the version you want sits on some branch of the repository, or if the package is in a subdirectory of the main repository.
# <img src='https://raw.githubusercontent.com/cefet-rj-dal/tspredit/master/inst/logo.png' align='centre' height='125' width='125'/> TSPred Integrated Tuning

<!-- badges: start -->
![GitHub Repo stars](https://img.shields.io/github/stars/cefet-rj-dal/tspredit?logo=Github)
![GitHub Repo stars](https://cranlogs.r-pkg.org/badges/tspredit)
<!-- badges: end -->

The Time Series Prediction with Integrated Tuning (TSPredIT) is based on DAL Toolbox with integrated hyperparameter optimization combining machine learning and data preprocessing. It also contains time series outliers removal, data augmentation, time series filtering, ensemble models, and a more flexible workflow design for Data Analytics tasks.

## Installation

The latest version of TSPredIT at CRAN is available at:
<https://CRAN.R-project.org/package=tspredit>

You can install the stable version of TSPredIT from CRAN with:

``` r
install.packages("tspredit")
```

You can install the development version of TSPredIT from GitHub [https://github.com/cefet-rj-dal/tspredit](https://github.com/cefet-rj-dal/tspredit) with:

``` r
library(devtools)
devtools::install_github("cefet-rj-dal/tspredit", force=TRUE, upgrade="never")
```

## Examples

- [Data manipulation](https://github.com/cefet-rj-dal/tspredit/tree/main/examples/data)
- [Prediction](https://github.com/cefet-rj-dal/tspredit/tree/main/examples/prediction)
- [Augmentation](https://github.com/cefet-rj-dal/tspredit/tree/main/examples/augment)
- [Filtering](https://github.com/cefet-rj-dal/tspredit/tree/main/examples/filter)

The TSPredIT is built on top of DAL Toolbox. Documentation of DAL Toolbox is made available at:
<https://cefet-rj-dal.github.io/daltoolbox/>

## Bugs and new features request
<https://github.com/cefet-rj-dal/tspredit/issues>

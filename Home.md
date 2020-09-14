This is the documentation wiki for the [gbdcd](https://github.com/leandromineti/gbdcd) R package. 

## Directory structure

- data/: datasets.
- tests/: unit tests.
- R/: source code for R functions.
- src/: source code for C++ functions.

## Development guidelines

The code in this repositoy follows the [tidyverse style guide](https://style.tidyverse.org/) as 
implemented on the [styler](https://styler.r-lib.org/) package.

## Unit testing

The unit tests are defined on `tests/testthat/test-gbdcd.R` file. The unit tests are performed by the [testthat](https://testthat.r-lib.org/) package
and can be performed by running:

```R
devtools::test()
```

## Documentation

Roxygen2 package. 

## Data

Data:
- aneelshape
- aneeldata

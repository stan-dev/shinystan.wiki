[![Travis-CI Build Status](https://travis-ci.org/stan-dev/shinystan.svg?branch=master)](https://travis-ci.org/stan-dev/shinystan)
[![CRAN_Status_Badge](http://www.r-pkg.org/badges/version/shinystan?color=blue)](http://cran.r-project.org/web/packages/shinystan)

### Install from CRAN

```{r}
install.packages("shinystan")
```

If this fails, try adding the arguments `type='source'` and/or `repos='http://cran.rstudio.com'`.
    
### Install from GitHub

To install the `shinystan` package from GitHub, first install the `devtools` package if not already installed:

```{r}
install.packages("devtools")
```

Once `devtools` is installed you can then install the `shinystan` package using the following command:

```{r}
devtools::install_github("stan-dev/shinystan", build_vignettes = TRUE)
```

-------    
To take advantage of all the features in the shinystan package, it is also 
recommended to install the [rsconnect](https://github.com/rstudio/rsconnect) 
package. You can do this by running

```{r}
devtools::install_github("rstudio/rsconnect")
```


---------------

If installation fails please let us know and we'll help you get the package installed and running properly. See the links at the bottom of the page.
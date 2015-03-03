### Latest version: _1.0.0_ (25 Feb 2015)
### Installation instructions for the latest version of shinyStan

**Step 1.** Open R (or RStudio) or restart if already open. 

If you don't have the `devtools` package install it by running 

    install.packages('devtools')

If you don't have the `knitr` package, or if your `knitr` version is older than v1.9 also install `knitr`

    install.packages('knitr')


**Step 2.** Load the `devtools` package and install shinyStan by running 

        library(devtools)
        source_url("https://github.com/stan-dev/shinystan/raw/develop/install_shinystan.R")
        install_shinystan()

If you prefer, you can download (or copy) the `install_shinystan` function [here](https://github.com/stan-dev/shinystan/blob/develop/install_shinystan.R) and run `install_shinystan()`. 

**Step 3.** After installation finishes restart R. 

You can then load the **shinyStan** package with `library(shinyStan)`.
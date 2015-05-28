### Latest version: _1.0.0_ (25 Feb 2015)
### Installation instructions for the latest version of shinyStan

**Step 1.** Open R (or RStudio) or restart if already open. 

If you don't have the `devtools` package install it by running 

    install.packages('devtools')

**Step 2.** Load the `devtools` package and install shinyStan by running 

        library(devtools)
        source_url("https://github.com/stan-dev/shinystan/raw/develop/install_shinystan.R")
        install_shinystan()

(By default the latest official release of shinyStan will be installed. To instead install the latest development version of shinyStan use `install_shinystan(branch = "develop")`.)

If you prefer, you can download (or copy) the `install_shinystan` function [here](https://github.com/stan-dev/shinystan/blob/develop/install_shinystan.R) and run `install_shinystan()`. 

**Step 3.** After installation finishes restart R. 

You can then load the shinyStan package with `library(shinyStan)`.



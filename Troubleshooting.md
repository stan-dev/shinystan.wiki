_Note: if you encounter problems not mentioned below (or if the suggestions below don't resolve your problem) please let us know and we'll try to help. You can submit an issue [here](https://github.com/stan-dev/shinystan/issues) or ask us a question on the [Stan Users Google Group](https://groups.google.com/forum/#!forum/stan-users)._


## Trouble installing shinyStan

[Installation fails when building vignettes](https://github.com/stan-dev/shinystan/wiki/Troubleshooting#installation-fails-when-building-vignettes)

[Installation fails because htmltools not available](https://github.com/stan-dev/shinystan/wiki/Troubleshooting#installation-fails-because-htmltools-not-available)

## Trouble using shinyStan

[Options/customization panels don't open/close](https://github.com/stan-dev/shinystan/wiki/Troubleshooting#optionscustomization-panels-dont-openclose)

[Text not visible (too dark) in options/customization panels](https://github.com/stan-dev/shinystan/wiki/Troubleshooting#text-not-visible-too-dark-in-optionscustomization-panels)

[R_fromJSON error](https://github.com/stan-dev/shinystan/wiki/Troubleshooting#r_fromjson-error)


***

### Installation fails when building vignettes 

If you get an error message like the following during installation

    * creating vignettes ... ERROR
    Error: processing vignette 'using-shinyStan.Rmd' failed with diagnostics:
    'html_vignette' is not an exported object from 'namespace:rmarkdown'
    Execution halted
    Error: Command failed (1)

then it probably means that you have an old version of `knitr` or `rmarkdown` installed. Try updating your `knitr` and `rmarkdown` packages and reinstalling shinyStan.

### Installation fails because htmltools not available

If you get an error message like the following during installation 

    ERROR: dependency 'htmlwidgets' is not available for package 'threejs'
    In addition: Warning message:
    package ‘htmlwidgets’ is not available (for R version 3.1.2) 

then try running the command `chooseCRANmirror()` and selecting a different CRAN mirror for downloading packages. The `htmlwidgets` package is definitely available for R 3.1.2 and most CRAN mirrors should work.



### Options/customization panels don't open/close

Try running the following code to install an alternate version of the shinyBS package

    devtools::install_github("ebailey78/shinyBS", ref = "f56e41b236ecda63c28af2ffd34b7b72a76c5ec5")

### Text not visible (too dark) in options/customization panels

Try running the following code to install an alternate version of the shinyBS package

    devtools::install_github("ebailey78/shinyBS", ref = "f56e41b236ecda63c28af2ffd34b7b72a76c5ec5")

### R_fromJSON error

While using shinyStan if you get an error message starting with `Error in .Call("R_fromJSON",` for example

    Error in .Call("R_fromJSON", ... some other stuff ...
    "R_fromJSON" not resolved from current namespace (RJSONIO)
    ERROR: [on_request_read] connection reset by peer

you should restart your R session and relaunch shinyStan. (For example, if you're using RStudio you don't need to quit, just restart your session by clicking on the 'Session' menu and then 'Restart R'). 
Note: if you encounter errors not mentioned below (or if the suggestions below don't resolve your problem) please let us know and we'll try to help. You can submit an issue [here](https://github.com/stan-dev/shinystan/issues) or ask us a question on the [Stan Users Google Group](https://groups.google.com/forum/#!forum/stan-users).


***


### Installation fails when building vignettes

If you get an error message like the following during installation

    * creating vignettes ... ERROR
    Error: processing vignette 'using-shinyStan.Rmd' failed with diagnostics:
    'html_vignette' is not an exported object from 'namespace:rmarkdown'
    Execution halted
    Error: Command failed (1)

then it probably means that you have an old version of the `knitr` package installed. Try updating `knitr` to version >= 1.9 and reinstalling shinyStan.

### Installation fails because htmltools not available 

If you get an error message like the following during installation 

    ERROR: dependency 'htmlwidgets' is not available for package 'threejs'
    In addition: Warning message:
    package ‘htmlwidgets’ is not available (for R version 3.1.2) 

then try running the command `chooseCRANmirror()` and selecting a different CRAN mirror for downloading packages. The `htmlwidgets` package is definitely available for R 3.1.2 and most CRAN mirrors should work (although a few don't apparently).  

### R_fromJSON error

While using shinyStan if you get an error message starting with `Error in .Call("R_fromJSON",` for example

    Error in .Call("R_fromJSON", ... some other stuff ...
    "R_fromJSON" not resolved from current namespace (RJSONIO)
    ERROR: [on_request_read] connection reset by peer

you should restart your R session and relaunch shinyStan. (For example, if you're using RStudio you don't need to quit, just restart your session by clicking on the 'Session' menu and then 'Restart R'). 
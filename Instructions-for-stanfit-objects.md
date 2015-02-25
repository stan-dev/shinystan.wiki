## Using **shinyStan** with `stanfit` objects

If your stan code is in the file `my_stan_code.stan` and you have your data in a `list` called `my_stan_data` in your global environment then you might do something like this to fit your model using RStan:

    library(shinyStan)
    library(rstan)
    my_stanfit <- stan(file = "my_stan_code.stan", 
                       data = my_stan_data)


Using **shinyStan** with `my_stanfit` is as easy as

    launch_shinystan(my_stanfit)

and **shinyStan** will launch. 

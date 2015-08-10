## Using ShinyStan with an mcmc.list, 3-D array, or list of matrices

### mcmc.list

If you have an `mcmc.list` object called `my_mcmc` then you can use the `as.shinystan` function to convert `my_mcmc` into a shinystan object (sso) that can then be used with `launch_shinystan`: 

    my_sso <- as.shinystan(my_mcmc)
    my_sso <- launch_shinystan(my_sso)

If, for example, the first 100 iterations in each chain in `my_mcmc` are burnin/warmup iterations, you should add the `burnin` argument when you call `as.shinystan`:

    my_sso <- as.shinystan(my_mcmc, burnin = 100)

You can also provide a name for your model using the `model_name` argument:

    my_sso <- as.shinystan(my_mcmc, burnin = 100, model_name = "Example")

If you specify `model_name` then ShinyStan will display the name of your model on the home page when launched.  


### 3-D array

To convert a 3-D array to a shinystan object make sure that the 3 dimensions of the array correspond to the *number of iterations* **x** *number of chains*  **x** *number of parameters*. You can then use `as.shinystan` exactly how it's used in the examples for `mcmc.list` objects above (you do *not* need to first convert your array to an `mcmc.list`).

### List of matrices

If you have separate chains that are each a matrix (with iterations as rows and parameters as columns) you can combine them in a list to pass to `as.shinystan`, for example:

    # Generate some fake data
    chain1 <- cbind(beta1 = rnorm(100), beta2 = rnorm(100), sigma = rexp(100))
    chain2 <- cbind(beta1 = rnorm(100), beta2 = rnorm(100), sigma = rexp(100))
    my_sso <- as.shinystan(list(chain1, chain2), model_name = "Example")

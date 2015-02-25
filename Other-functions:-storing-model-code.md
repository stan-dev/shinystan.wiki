## Other functions in the shinyStan package

### Storing your model code in a `shinystan` object

For models fit using [**RStan**](http://mc-stan.org) the model code will automatically be stored in the `model_code` slot of your `shinystan` object. When **shinyStan** is open you can view your model code in the *Model Code* tab. 

If you did not use the **RStan** package to fit your model (maybe you used Bugs or JAGS, etc.) then, if `X` is your `shinystan` object you can add your model code by using the `include_model_code` function like this: 

    my_code <- "
      model {
       for (i in 1:length(Y)) {
        Y[i] ~ dpois(lambda[i])
        log(lambda[i]) <- inprod(X[i,], theta[])
       }
       for (j in 1:J) {
        theta[j] ~ dt(0.0, 1.0, 1.0)
       }
     }
    "
    X <- include_model_code(X, my_code)
    launch_shinystan(X) 

Your code will then be viewable in the 'Model Code' tab. 
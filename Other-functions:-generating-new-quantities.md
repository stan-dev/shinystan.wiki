## Other functions in the **shinyStan** package

### Generating new quantities

You can a new parameter as a function of one or two existing parameters to your `shinystan` object by using the `generate_quantity` function. For example, assume `X` is a `shinystan` object and two of the parameters are `alpha` and `beta`. We could add a parameter `gamma` that is the inverse logit of `beta` using the code

    inv_logit <- function(x) 1/(exp(-x) + 1)
    X <- generate_quantity(sso = X, fun = inv_logit,
                       param1 = "beta", new_name = "gamma")


The argument `sso` is the `shinystan` object, `fun` is the function we want to use, `param1` is the name of the parameter to apply the function to, and `new_name` is the name to give the new parameter. 

Adding a parameter as a function of two parameters just requires specifying the `param2` argument and providing a function of two variables. For example, we can add a parameter `delta` to `X` that is the squared difference of `alpha` and `beta` like this

    X <- generate_quantity(sso = X, fun = function(x,y) (x-y)^2,
                       param1 = "alpha", param2 = "beta", 
                       new_name = "delta")

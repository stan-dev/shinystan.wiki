### Storing your model code in a shinystan object

For Stan models (fit using [RStan](http://mc-stan.org)) the model code will automatically be stored in the `model_code` slot of your shinystan object. When the ShinyStan app is open you can view your model code on the Model Code page. 

If you did not use Stan to fit your model (maybe you used Bugs or JAGS, etc.) then you can add your code while using the app by pasting it into the text box on the Model Code page and clicking the save button. You can also use the `model_code` function in the **shinystan** package to add code to an existing shinystan object `sso`:

```{r}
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
sso <- model_code(sso, code = my_code)
```

Your code will then be viewable in the 'Model Code' tab the next time you call `launch_shinystan`.
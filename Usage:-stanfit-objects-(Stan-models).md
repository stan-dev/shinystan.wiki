### stanfit objects 

If `my_fit` is a stanfit object then launching the ShinyStan app is as easy as 

```{r}
library("shinystan")
my_sso <- launch_shinystan(my_fit)
```
where `my_sso` is whatever you want to name the shinystan object that is returned after you close the app. You can also launch the app without saving a shinystan object by just using `launch_shinystan(my_fit)`. 


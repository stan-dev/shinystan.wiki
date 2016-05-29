### Deploying a ShinyStan app to shinyapps.io

Create a ShinyStan app unique to your model and host it online with RStudio's ShinyApps service (shinyapps.io). Each app you deploy will have a unique url. (Note: even if you don't use RStudio you can still use ShinyApps.) 


**Step 1: Sign up for a (free or paid) ShinyApps account**

To deploy your app to RStudio's shinyapps.io you will need a ShinyApps account. If you don't already have one you can sign up at [www.shinyapps.io](http://www.shinyapps.io/). The only limit to the number of different ShinyStan apps you can deploy is any limit set by RStudio for the [type of ShinyApps account](https://www.shinyapps.io/#pricing) you sign up for.


**Step 2: Setup your account** 

After signing up for a ShinyApps account, follow the [instructions](http://shiny.rstudio.com/articles/shinyapps.html) for setting up your account on your local system using the **rsconnect** package. **rsconnect** should have been installed automatically when you installed **shinystan**, but if you don't have the **rsconnect** package you can install it by running 

```{r}
install.packages("rsconnect")
```

**Step 3: Use `deploy_shinystan` to deploy your app**

The `deploy_shinystan` function in the **shinystan** package will deploy a ShinyStan app unique to your model to RStudio's ShinyApps service. For example, the [ShinyStan online demo](https://jgabry.shinyapps.io/ShinyStan2Preview) was created this way. If `sso` is the shinystan object corresponding to the model you want to use for your app, then you can deploy the app to ShinyApps like this:

```{r}
deploy_shinystan(sso, appName = "appname", account = "username")
```

where the `appName` argument is the name you want to use for your app and `account` is your ShinyApps username (obtained in Step 1, above). If you only have one ShinyApps account configured then it should also work if you omit the `account` argument. 

If the deployment process is successful the URL for your app (probably `username.shinyapps.io/appname`) will be printed to the console and it should open in your web browser. You can also view your app by going to shinyapps.io and logging into your account.
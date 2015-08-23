This section uses `getAllometryParams()` and `batch()` to calculate allometry parameters at multiple spatial (plot, site, region) and temporal (monthly, seasonally) scales.

This code assumes you have the data files saved as tab-delimited text files in a single directory. If that's not the case, modify the first few lines accordingly. 

___



###Monthly, plot-scale allometry


**Load data**

``` R
# data from individual months are located in `directory` folder
directory <- "C:/RDATA/SPAL_allometry/data_LUM123/"
filenames <- paste0(directory, list.files(directory, pattern = "data_CWC_20"))
dat <- lapply(filenames, read.delim) 
```


**Calculate monthly parameters**

``` R
# a single month, all plots
getAllometryParams(dataset = dat[[1]])

#  monthYear month year site plot  coef.live   exp.live MSE.live ...
# 1    Apr-14     4 2014  LUM LUM1 0.26887352 0.03582365 3.012828 ...
# 2    Apr-14     4 2014  LUM LUM2 0.09204442 0.04617278 1.149027 ...
```

To estimate parameters for all months (and all plots, in this example), use `batch()`:

``` R
allomParams <- batch(inputList = dat, fun = getAllometryParams)
allomParams
```


The `sitesIncluded` argument is used to specify a site ("LUM", "TB", or "all") to focus on:


``` R
allomParams.LUM <- batch(inputList = dat, fun = getAllometryParams, 
                     sitesIncluded = "LUM")
allomParams.LUM
```


If no data is available for a site, a note to that effect is printed to the console, and the dataset produced has NA's in place of data:


``` R
getAllometryParams(dataset = dat[[1]], sitesIncluded = "TB")

# [1] "no plots from TB were found on Apr-14. Try `all`."
#   monthYear month year site plot coef.live exp.live MSE.live r.live coef.dead ...
# 1    Apr-14     4 2014   NA   NA        NA       NA       NA     NA        NA  ...
```

The `returnData` argument optionally returns a dataset including data from all of the months processed. If `returnData = 'TRUE'`, a list is returned instead of a dataframe. The first element of the list contains the allometry parameters. The second element is the combined dataset.

``` R
LUM.data <- getAllometryParams(dataset = dat[[3]], sitesIncluded = "LUM", 
               returnData = "TRUE")

# allometry parameters are in first element
LUM.data[[1]]

# data is in second list element
LUM.data[[2]]
```



###Seasonal, plot-scale allometry

First, load data for the months you want to aggregate:

``` R
summerList_2014 <- paste0(directory, list.files(directory, 
                     pattern = "2014_06|2014_07|2014_08"))
summerDat <- lapply(summerList_2014, read.delim)
```

Then, combine the datasets using `getAllometryParams()` and the `returnData` argument. Data can't easily be aggregated outside of this approach because data differ in the number and name of columns.

``` R
for (i in 1:length(summerDat)) {
  # the "[2]" indicates that you're ignoring the parameters and just returning 
  # a combined dataset  
  tempData <- getAllometryParams(dataset = summerDat[[i]], 
                sitesIncluded = "all", returnData = "TRUE")[[2]]
  if (i == 1) {
    combinedData <- tempData
  } else {
    combinedData <- rbind(combinedData, tempData)
  }
}

head(combinedData)
```

Now, running `getAllometryParams()` over that new, combined dataset will return seasonal allometry parameters.

``` R
summerAllom <- getAllometryParams(dataset = combinedData, returnData = "TRUE")

# seasonal allometry parameters on the plot-scale 
summerAllom[[1]]

# always a good idea to verify the data:
# these should be identical to the rows in summerAllom[[1]] (above)
getAllometryParams(dataset = summerAllom[[2]], sitesIncluded = "LUM")

# this should be identical to un-aggregated Aug-14 data, because
# TB only has August data for 2014
getAllometryParams(dataset = summerAllom[[2]], sitesIncluded = "TB") 

allomParams.TB <- batch(inputList = dat, fun = getAllometryParams, 
                    sitesIncluded = "TB")
allomParams.TB # and it is!
```





###Seasonal, site-scale allometry

``` R
# get seasonal parameters for LUMCON marsh, pooling all plots
LUM.seasonal <- getAllometryParams(dataset = summerAllom[[2]], 
  sitesIncluded = "LUM", combinePlots = "TRUE")


### verify the data
data <- summerAllom[[2]]
siteName <- 'LUM'
x          <- data$hgt[data$type %in% c("Live", "LIVE", "live") & 
                (rownames(data) %in% grep(siteName, data$site))]
y          <- data$mass[data$type %in% c("Live", "LIVE", "live") & 
                (rownames(data) %in% grep(siteName, data$site))]
coefs      <- coef(model <- nls(y ~ I(a * exp(b * x)), 
                start = list(a = 0.1, b = 0.1)))
predicted           <- coefs[1] * exp(coefs[2] * x)
squared_error       <- (predicted - y)^2

# coef.live
coefs[1] 
# exp.live 
coefs[2] # MSE.live
sum(squared_error, na.rm = T)
# r.live 
sqrt(1 - (deviance(model)  / sum((y[!is.na(y)] - mean(y, na.rm = T))^2))) 

# Those data should match values in LUM.seasonal
LUM.seasonal 
```



###Seasonal, region-wide allometry

At this point it is straightforward to parameterize an allometric model using data from both marshes (pooling all plots):

``` R
# regional allometry (unweighted pooling of LUM and TB plots)
getAllometryParams(dataset = summerAllom[[2]], 
  sitesIncluded = "all", combinePlots = "TRUE")
```
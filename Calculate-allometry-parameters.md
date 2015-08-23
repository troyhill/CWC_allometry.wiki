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

#  monthYear month year site plot  coef.live   exp.live MSE.live    r.live coef.dead   exp.dead MSE.dead    r.dead
# 1    Apr-14     4 2014  LUM LUM1 0.26887352 0.03582365 3.012828 0.9521768 0.3334421 0.03489042 2.938267 0.9904130
# 2    Apr-14     4 2014  LUM LUM2 0.09204442 0.04617278 1.149027 0.9446909 0.3057352 0.02916562 2.123903 0.6493111
```

To estimate parameters for all months (and all plots, in this example), use `batch()`:

``` R
allomParams <- batch(inputList = dat, fun = getAllometryParams)
allomParams
```

The `sitesIncluded` argument is used to specify a site ("LUM", "TB", or "all" by default) to focus on
``` R
allomParams.LUM <- batch(inputList = dat, fun = getAllometryParams, sitesIncluded = "LUM")
allomParams.LUM
```

If no data is available for a site, a note to that effect is printed to the console, and the dataset produced has NA's in place of data:

``` R
getAllometryParams(dataset = dat[[1]], sitesIncluded = "TB")

# [1] "no plots from TB were found on Apr-14. Try `all`."
#   monthYear month year site plot coef.live exp.live MSE.live r.live coef.dead exp.dead MSE.dead r.dead
# 1    Apr-14     4 2014   NA   NA        NA       NA       NA     NA        NA       NA       NA     NA
```

The `returnData` argument optionally returns a dataset including data from all of the months processed. If `returnData = 'TRUE'`, a list is returned instead of a dataframe. The first element of the list contains the allometry parameters. The second element is the combined dataset.

``` R
LUM.data <- getAllometryParams(dataset = dat[[3]], sitesIncluded = "LUM", returnData = "TRUE")

# allometry parameters are in first element
LUM.data[[1]]

# data is in second list element
LUM.data[[2]]
```

**Calculate seasonal parameters**

``` R
# get some data from NOAA
data <- noaa(station = "The Battery", 
             begindate = 20150101, enddate = 20150531, 
             interval = "6 minute", datum = "NAVD")

# extract high and low tides
batt.HL <- HL(level = data[, 2], time = data[, 1])

# find MHW for the period of interest
MHW <- mean(batt.HL$level[batt.HL$tide == "H"])




# show how flooding frequency changes with elevation
elevs     <- data.frame(elev = seq(from = 0, to = 1.5, by = 0.005))
elevs$frq <- fld.frq(z = elevs$elev, 
                     ht = batt.HL[batt.HL$tide == "H", "level"])

plot(elevs, pch = 19, cex = 0.6, las = 1,
     ylab = "flooding frequency (% of tides)",
     xlab = "elevation")

```
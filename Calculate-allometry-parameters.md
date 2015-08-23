This section uses `getAllometryParams()` and `batch()` to calculate allometry parameters at multiple spatial (plot, site, region) and temporal (monthly, seasonally) scales.

This code assumes you have the data files saved as tab-delimited text files in a single directory. If that's not the case, modify the first few lines accordingly. 
___

###Monthly, plot-scale allometry parameters

**Load data**

``` R
# data from individual months are located in `directory` folder
directory <- "C:/RDATA/SPAL_allometry/data_LUM123/"
filenames <- paste0(directory, list.files(directory, pattern = "data_CWC_20"))
dat <- lapply(filenames, read.delim) 
```

**Calculate parameters**
``` R
# a single month, all plots
getAllometryParams(dataset = dat[[1]])

# [1] "no plots from TB were found on Apr-14. Try `all`."
#   monthYear month year site plot coef.live exp.live MSE.live r.live coef.dead exp.dead MSE.dead r.dead
# 1    Apr-14     4 2014   NA   NA        NA       NA       NA     NA        NA       NA       NA     NA

# use `batch()` to get data for all months (and all plots, in this example)
allomParams <- batch(inputList = dat, fun = getAllometryParams)

# or use the `sitesIncluded` argument to specify a site to focus on
allomParams <- batch(inputList = dat, fun = getAllometryParams, sitesIncluded = "LUM")

```

If no data is available for a site, a note to that effect is printed to the console, and the dataset produced has NA's in place of data:

``` R
getAllometryParams(dataset = dat[[1]], sitesIncluded = "TB")

```

**Output**


**Example**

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
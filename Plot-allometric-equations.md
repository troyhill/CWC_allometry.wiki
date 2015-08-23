This section uses `plotAllom()` to create graphs of raw height/mass data and corresponding allometric relationships.

This code assumes you have the data files saved as tab-delimited text files in a single directory. If that's not the case, modify the first few lines accordingly. 

___



**Load data**

This code creates plots for data from single month time periods. First, load some data:

``` R
# data from individual months are located in `directory` folder
directory <- "C:/RDATA/SPAL_allometry/data_LUM123/"
filenames <- paste0(directory, list.files(directory, pattern = "data_CWC_20"))
dat <- lapply(filenames, read.delim) 
```


**Plot data**

By default, data are saved as a .png file in your working directory. If the `save` argument is `FALSE`, the plot will just be shown in R.

``` R 
# find the working directory
getwd()

# print plot to screen
plotAllom(dat[[2]], save = "FALSE")

# save to working directory
plotAllom(dat[[2]])
```

![plot?](https://github.com/troyhill/images/blob/master/Allom-May-14_both.png "May 2014 data")



 The `site` argument can limit the amount of data plotted. This argument can be "all", "TB", or "LUM". By default, only LUMCON sites are plotted.

``` R
# plot LUMCON only (site argument isn't necessary, since "LUM" is the default)
plotAllom(dat[[2]])

plotAllom(dat[[2]], type = "Live", site = "all")
# Because the last two commands deal with data from the same month,
# the file saved to the working directory was overwritten. To avoid this,
# one option is to change the working directory between batches of plots.
```

![plot?](https://github.com/troyhill/images/blob/master/Allom-May-14_allSites.png "May 2014 data")

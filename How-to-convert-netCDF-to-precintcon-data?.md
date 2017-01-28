```R
library(ncdf4)

nc <- nc_open("../../Downloads/sa24.daily.2.5.1940-2012.nc")

i = 0

for (lon in 1:length(nc$var$precip$dim[[1]]$vals)) 

  for (lat in 1:length(nc$var$precip$dim[[2]]$vals)) {

    precip <- ncvar_get(nc, "precip", start = c(lon, lat, 1), count = c(1, 1, 26419))
    
    if (sum(is.na(precip)) != 26419) { # checking dataset has not null values      
      lon.val  <- nc$var$precip$dim[[1]]$vals[lon]
      lon.name <- paste(format(abs(lon.val), nsmall = 1), ifelse(lon.val < 0, "W", "E"), sep = "")
      lon.name <- paste(ifelse(abs(lon.val) < 10, "0", ""), lon.name, sep = "")
      lat.val  <- nc$var$precip$dim[[2]]$vals[lat]
      lat.name <- paste(format(abs(lat.val), nsmall = 1), ifelse(lat.val < 0, "S", "N"), sep = "")
      lat.name <- paste(ifelse(abs(lat.val) < 10, "0", ""), lat.name, sep = "")
      print(paste(lat.name, lon.name, sep = "_"))
      i = i + 1
    }
  }
```
### Table of Contents
- Description
- Parameters
- Calculation Example
- Plot Example

### Description
Function `pn` accepts a daily or monthly precipitation serie and emits the Percent of Normal (PN) index of months, seasons, or decades;

### Parameters

**object**: a daily or monthly precipitation dataset;

**interval**: the number of months applied for calculating the PN index

**scale**: the scale used for calculating the percentage of normal, which should be either "w" for weak (not supported yet), "m" for month, "s" for season, or "d" for decades.

### Calculation Example

```
library(precintcon)

precipt <- read.data("/home/precintcon/data-serie.csv", sep = ";", dec = ".", header = T)

pn(precipt, scale = "d")
```

### Plot Example

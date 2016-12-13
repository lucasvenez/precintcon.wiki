### Table of Contents
- [Description](#description)
- [Parameters](#parameters)
- [Calculation Example](#calculation-example)
- [Plot Example](#plot-example)

### Description
Function `pci` accepts a daily or monthly precipitation serie and emits the Percent of Normal (PN) index of months, seasons, or decades;

### Parameters

**object**: a daily or monthly precipitation dataset.

### Calculation Example

```
library(precintcon)

precipt <- read.data("/home/precintcon/data.csv", sep = ";", dec = ".", header = T)

pci(precipt)
```

### Plot Example

```
library(precintcon)

precipt <- read.data("/home/precintcon/data.csv", sep = ";", dec = ".", header = T)

pplot.pci(precipt)
```
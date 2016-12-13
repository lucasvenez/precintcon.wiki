## Calculating

```
library(precintcon)

precipt <- read.data("/home/precintcon/data.csv", sep = ";", dec = ".", header = T)

pn(precipt)
```

## Plotting

```
library(precintcon)

precipt <- read.data("/home/precintcon/data.csv", sep = ";", dec = ".", header = T)

pplot.pn(precipt)
```
The Percent of Normal (PN) is calculated as:

```
library(precintcon)

precipt <- read.data("/home/precintcon/data.csv", sep = ";", dec = ".", header = T)

pn(precipt)
```
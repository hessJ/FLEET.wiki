Here is a simple way that you supplement FLEET's reference files with your own annotations. 
```
# Simple example

# Required package
require(GenomicRanges)

## Random start sites
newannot = data.frame(chr = sample(c(1:22), 10000, replace = T),
  start = runif(10000, min = 10000, max = 10e6))

## Random end sites (between 200 and 500 bp long)
newannot$end = newannot$start + runif(10000, min = 200, max = 500)

newannot$id = paste("MyExperimentalTarget")
newannot$tissue = "MyTissueType"

# format as GRanges object
newannot.gr = GRanges(seqnames = paste("chr", newannot$chr, sep = ""),
                      IRanges(start = newannot$start,
                              end = newannot$end),
                      strand = "*", id = newannot$id, tissue = newannot$tissue)

saveRDS(newannot.gr, file = "PATH_TO_FLEET/newannot.Rdata")
```
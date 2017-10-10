Users can quickly generate annotation tables formatted for FLEET using the script `makeannot.R`, and copying the output over to the `/annotations/` directory.

``` Example of how to set up annotations (GRanges format) and save as .Rdata

# Navigate to directory where FLEET is saved....
# setwd("~/FLEET")

set.seed(315)
seqnames = c("chr1")
start = runif(min = 1000, max = 100e5, 200)
end = start + runif(min = 50, max = 200, 200)
id = paste("idName_",1:length(start), sep="")

annotations = data.frame(seqnames, start, end, id)

annotation.gr = GRanges(seqnames = annotations$seqnames, IRanges(start = annotations$start, end = annotations$end), strand = "*", ID = annotations$id)

saveRDS(annotation.gr, path = "annotations/NEWANNOTATION.Rdata")
```
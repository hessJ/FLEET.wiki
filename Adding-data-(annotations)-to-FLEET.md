# Example of how to add SNP-to-annotation data sets in a way that is properly formatted for FLEET 

`#``### chromosomal conformation capture (.tsv) DNA-DNA interactions```

```# load packages```
```require(GenomicRanges)```
```require(TxDb.Hsapiens.UCSC.hg19.knownGene)```
```require(org.Hs.eg.db)```
```require(FDb.UCSC.snp137common.hg19)```

```# load SNP positions (hg19 distribution)```
```snp137 = features(FDb.UCSC.snp137common.hg19)```

```# point to file containing annotations (chrom, bp_start, bp_end, id)```
```ddfiles = list.files(path = "~/Documents/encode/chrom3d/", pattern = ".tsv", full.names = T)```
```ddfiles```

```# load genes coordinates (hg19 distribution)```
```genes = genes(keepStandardChromosomes(TxDb.Hsapiens.UCSC.hg19.knownGene))```

```# loop over files, import data, format as GRanges object, spread out to wide format, save as a SERIES+k.Rdata file ```
```dd_read = list()```
```for( i in 1:length(ddfiles)){```
  
  ```tmp = read.table(ddfiles[[i]], sep = "\t", header = T)```
 
  ```interaction_gene = GRanges(seqnames = tmp$chrom2, IRanges(start = tmp$start2, end = tmp$stop2))```
  ```interaction_gene$index = 1:length(interaction_gene)```
  ```overlaps = findOverlaps(interaction_gene, genes)```
  ```interaction_hits = interaction_gene[queryHits(overlaps)]```
  ```interaction_hits$id = elementMetadata(genes[subjectHits(overlaps)])$gene_id```
  ```interaction_hits$symbol = select(org.Hs.eg.db, keys=as.character(interaction_hits$id), keytype="ENTREZID", columns="SYMBOL")$SYMBOL```
  
  ```tmp = tmp[rownames(tmp) %in% interaction_hits$index, ]```
  ```tmp = tmp[match(interaction_hits$index, rownames(tmp)), ]```
  ```tmp$genes_site2 = interaction_hits$symbol```
  ```tmp = tmp[!duplicated(tmp), ]```
  
  ```tmp.gr = GRanges(seqnames = tmp$chrom1, IRanges(start = tmp$start1, end = tmp$stop1), id = tmp$genes_site2)```
  
  ```snp_hits = findOverlaps(snp137, tmp.gr)```
  
  ```snp_annot = snp137[queryHits(snp_hits)]```
  ```annot_hits = tmp.gr[subjectHits(snp_hits)]```
  
  ```snp_annot$id = annot_hits$id```
  
  ```snp_annot = data.frame(SNP = names(snp_annot),```
                         ```ID = snp_annot$id)```
  ```snp_annot = snp_annot[!duplicated(snp_annot), ]```
  ```snp_annot$values = 1```
  
  ```snp_wide = tidyr::spread(snp_annot, ID, values)```
  ```snp_wide[is.na(snp_wide)] = 0 ```
  
  ```saveRDS(snp_wide, file = paste("~/Google Drive/mac_storage/encode/snp_annot_wide/HIC+SERIES",i,".Rdata", sep = ""))```
  
```}```

## Simple guide

### Basic options
1. Open fleet.R 
2. Modify `path_to_fleet` to specify full path to fleet.R source code 
3. Modify `path_to_gwas` to specify full path to GWAS file to be analyzed
4. Modify the string after `snp_field` to match the header of rsID column in the GWAS file
5. Modify the string after `clump_field` to match the header of p-value column in the GWAS file
6. Optional: Modify `permStartThreshold` as you see fit. Note that permutations will significantly increase the time it takes for FLEET to run. The default setting is `5e-05`. Setting this to `1` will run permutations on each annotation (>14 hours of run time expected). Setting the value at or near `0` will effectively skip permutations. Total run time without permutations is ~20 minutes. 

### Advanced options
1. You can adjust the LD-clumping parameter `r2` as desired. The default (recommended) value is `0.2`
2. You can adjust the window around SNPs for clumping with the option `ld_window`. The default (recommended) value is `500`
3. `FLEET` is equipped to handle parallel processing for `clumping`. The default `n_cores` is set to `2`. Setting this value too high can crash `FLEET`.

### How long should FLEET run for? 
+ This depends on how many LD-clumps are recovered from `Plink`, which depends on several factors (i.e., sample size, heritability, polygenic structure) 
+ Time will vary according to the amount of enrichment detected in your GWAS. From experience, a GWAS yielding ~100k clumps will require 20-30 minutes to run the weighted regression test combined across all categories. If many annotations are enriched in your GWAS (default p < 5e-05), then permutations will take extra time (~30 seconds per annotation). Permuting every annotation (i.e., `permStartThreshold = 1`) will take > 14 hours to complete.
+ The longest steps in `FLEET` are (a) `--clump` (can be optimized by tweaking `n_cores`) and (b) the enrichment analysis of `HISTONE` and `RBP` categories because these tracks have the most individual annotations relative to other categories.

### Tips and tricks:
`fleet.R` is setup to handle the serial processing of multiple GWAS. This assumes that each of the GWAS files have the same headers for `snp_field` and `clump_field`. If you would like to analyze multiple GWASs in a single run, then switch the `path_to_gwas` string to the following option: `path_to_gwas = list.files(path = PATH_TO_GWAS_FILES, pattern = "", full.names = TRUE)`. This option works best if you have set aside your GWAS files in a specific directory. If you would like to adapt FLEET for a cluster, please contact the author for help. 

## 1. Downloading 1000G reference data (CEU population, pre-QC'd) and positional maps of functional/regulatory elements

Before starting, you should have registered for a Synapse account and become a certified user to download data.

### Synapse command-line process (suitable for Mac, Linux, and cygwin)
1. Download Synapse client at the following link:
http://docs.synapse.org/articles/getting_started.html#installing-synapse-clients

`synapse login -u USERNAME -p PASSWORD --rememberMe`

2. Download project files for FLEET to your working directory:
`synapse get -q 'SELECT * FROM file WHERE parentId == "syn8547501"' --downloadLocation PATH_TO_WORKING_DIRECTORY`

### Or just download files through your browser at:
https://www.synapse.org/#!Synapse:syn8547501/files/

## 2. Download Plink v1.9 and place in working directory 
You can skip this step if Plink is already installed on your machine and part of your path  

i.e., editing your `.mybashrc` config file in MacOS with emacs

1. `emacs ~/.my.bashrc`
2. Type in `export PATH=$PATH:/PATH/TO/PLINK` to new line
3. Control-x Control-s Control-x control-c
3. `source ~/.mybashrc` to incorporate changes

## 3. R needs to be installed to run FLEET
https://cran.r-project.org/mirrors.html (R latest version)
https://www.rstudio.com/products/rstudio/download/ (Rstudio)

+ Install the following packages:
1. `plyr`
2. `foreach` and `doParallel`
3. `GenomicRanges`
4. `ggplot2` and `ggrepel`
5. `data.table`
6. `xtable`

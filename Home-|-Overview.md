**Welcome to the FBCanalysis wiki!**

_The following manual gives an overview of the included applicable functions within the FBCanalysis package._

**add_clust2enrich(enrich, clustdat)**: Add clustering assignments to enrichment data frame

Arguments
enrich Preprocessed enrichment data frame (also see function: add_enrich) clustdat Object of type list storing clustering data (also see function: clust_matrix)
Value
Processed enrichment data frame with added column indicating cluster assignments
Examples
list <- patient_list('.../ts_demofiles1') #files can be drawn from GitHub demo files (https://github.com/MrMax #Sampling frequency is supposed to be daily
clustering <- clust_matrix(matrix, method = "kmeans", nclust = 3)
enr <- add_enrich(list, '.../enrichment_dat.csv') #file can be drawn from GitHub demo files
    enr <- add_clust2enrich(enr, clustering)
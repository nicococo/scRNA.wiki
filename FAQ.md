## Common Errors

* ERROR (_scRNA-source.sh_ and _scRNA-target.sh_): Intel MKL FATAL ERROR: Cannot load libmkl_avx.so or libmkl_def.so.

If this error occurs and Anaconda open data science platform is used, then use 
the *conda install mkl first*.


* ERROR (_scRNA-target.sh_): Number of common genes must not be 0!

No gene id in the source data can be found in the target data.
This can happen if source and target dataset use different descriptions of gene ids,
e.g. Ensembl gene/transcript descriptors and Gene names.


* ERROR (_scRNA-source.sh_ and _scRNA-target.sh_): Number of genes/transcripts in data and gene-ids must coincide.

While loading gene ids and corresponding data, it turns out that they
don't have the same size. In general, scRNA assumes that the number of
genes/transcripts in the data is the same as in the gene id files. Hence,
this is a 1-on-1 matching. 
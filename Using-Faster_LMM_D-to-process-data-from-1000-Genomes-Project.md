# Background


Faster_LMM_D is a lightweight linear mixed-model solver for use in genome-wide association studies (GWAS). It implements Linear Regression, Logistic Regression, Univariate Linear Mixed Models to study association between variants in a cohort. Multivariate Linear Mixed Models , Bayesian Sparse Mixed Models and Variance Component Models are under active development. 

Faster_LMM_D is unique and different from existing GWAS tools because it leverages GPUs for code acceleration. 

Faster_LMM_D was initially foussed on Mice Genome data and now we are trying to get it ready for processing human genomics data. Currently Faster_LMM_D uses BIMBAM dosage file for Genotype input. To make it ready for human genome data, we need Faster_LMM_D to process VCF format(version 4.2). Another challenge is to speed the IO since we are handling very large volume of data. Since the GPUs can process a lot of data at once, IO seems to be a bottleneck. When we are running Faster_LMM_D on a cluster, the IO proves to be a bottleneck. So, loading all the Genotype data in RAM at once, we can speed up the GWAS tests. 

The goal of the [1000 Genomes Project](http://www.internationalgenome.org/about) was to find most genetic variants with frequencies of at least 1% in the populations studied.

The 1000 Genomes Project took advantage of developments in sequencing technology, which sharply reduced the cost of sequencing. It was the first project to sequence the genomes of a large number of people, to provide a comprehensive resource on human genetic variation. Data from the 1000 Genomes Project was quickly made available to the worldwide scientific community through freely accessible public databases.

The following documentation proposes an end to end solution for processing human Genome data to process raw VCF data and end up with P-values/wald-stats/chi-stats from GWAS tests.


# Technical Description

## Turn Faster_LMM_D into a Interactive service
Options:
* Loop the application
* Build a SystemD service

## Existing VCF parsers
* Hard calls
* Genotype probablities
* Multiple allelic variants
* QC tools vs Bio-vcf vs Inmemory DMatrix
* Read parallel 

## Reference Genome Data (GRCh38)

## Imputation

## Break the file into smaller files

## Read the file from RAM into DMatrix

## Comparing with the existing Apache software
* Columnar Format with Apache Parquet 
* Data Serialization with Apache Avro
* Apache RDD and Apache Arrow with Persistent in-memory DMatrix Distributed

## Storing the data into a database(disk)


# Timeline
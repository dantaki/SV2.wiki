## Introduction

SV<sup>2</sup> (support-vector structural-variant genotyper) is a machine learning algorithm for genotyping deletions and duplications from paired-end whole genome sequencing data. SV<sup>2</sup> can rapidly integrate variant calls from multiple SV discovery algorithms into a unified callset with high genotyping accuracy and detection of *de novo* mutations. 

SV<sup>2</sup> is an open source software written in Python/Cython that exploits four features of SV: read depth, discordant paired-ends, split-reads, and heterozygous allele depth in a supervised support vector machine classifier. 

Required inputs include a BAM file with supplementary alignment tags (SA), a SNV VCF file with allele depth, and either a BED or VCF of SV to genotype. SV<sup>2</sup> operates in three stages: preprocessing, feature extraction , and genotyping. SV<sup>2</sup> outputs a BED and VCF file of genotypes along with annotations for genes, repeats, and other befitting statistics for SV analysis. 

For more information or citing SV<sup>2</sup> please refer to the [bioRxiv preprint](http://biorxiv.org/content/early/2017/03/17/113498.article-metrics).

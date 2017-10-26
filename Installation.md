##  Table of Contents
* [Prerequisites](Installation#prerequisites)
* [pip install](Installation#install-with-pip)
* [Manual install](Installation#manual-install)
* [Configure SV<sup>2</sup>](Installation#configure)
* [Check installation](Installation#check-installation)

---

## Prerequisites
* [python 2.7](https://www.python.org/)
  * [cython](https://github.com/cython/cython)
  * [numpy](http://www.numpy.org/)
  * [pandas](http://pandas.pydata.org/)
  * [pybedtools](https://daler.github.io/pybedtools/)
  * [pysam 0.9+](https://github.com/pysam-developers/pysam)
  * [scikit-learn 0.17](http://scikit-learn.org)
* [bedtools 2.25.0](https://github.com/arq5x/bedtools2/releases) or later

---

Users can install with `pip` or manually install SV<sup>2</sup>.

## Install with `pip`

*Recommended*

```
$ pip install https://github.com/dantaki/SV2/releases/download/sv2v1.3.2/sv2-1.3.2.tar.gz
```
---

## Manual Install

> [Source Files :floppy_disk:](#source-files)

```
$ wget https://github.com/dantaki/SV2/releases/download/sv2v1.3.2/sv2-1.3.2.tar.gz
$ tar -zxvf sv2-1.3.2.tar.gz
$ cd sv2-1.3.2/

$ python setup.py install [--prefix <PYTHONPATH>]
```
* define `--prefix <PYTHONPATH>` for local installation
* ignore numpy compilation warnings

---

## Configure

SV<sup>2</sup> requires one FASTA file to run.

* [hg19 FASTA](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/human_g1k_v37.fasta.gz)

* [hg38 FASTA](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/GRCh38_reference_genome/GRCh38_full_analysis_set_plus_decoy_hla.fa)

* [mm10 FASTA](http://hgdownload.cse.ucsc.edu/goldenpath/mm10/chromosomes/)

### Configure command
*required before genotyping*
```
$ sv2 -hg19 <hg19.fa> -hg38 <hg38.fa> -mm10 <mm10.fa>
```

Fasta files must be indexed with `samtools faidx FASTA`

---

## Check Installation

```
$ sv2 -help 
usage: sv2 [-h] [-i I] [-b [B [B ...]]] [-v [V [V ...]]] [-c C] [-g G]
           [-pcrfree] [-M] [-s S] [-o O] [-merge] [-min-ovr MIN_OVR]
           [-pre PRE] [-feats FEATS] [-load-clf LOAD_CLF] [-clf CLF]
           [-hg19 HG19] [-hg38 HG38]

                       ____
  _____________   ___ |___ \
 /   _____/\   \ /   // ___/
 \_____  \  \   Y   //_____)
 /        \  \     /
/_________/   \___/
Support Vector Structural Variation Genotyper
Version 1.3.2    Author: Danny Antaki <dantaki@ucsd.edu>    github.com/dantaki/SV2

optional arguments:
  -h, --help            show this help message and exit

input arguments:
  -i I, -in I           Tab delimited input [ID, BAM-PATH, VCF-PATH, M/F]
  -b [B [B ...]], -bed [B [B ...]]
                        BED file(s)
  -v [V [V ...]], -vcf [V [V ...]]
                        VCF file(s)

genotype arguments:
  -c C, -cpu C          Parallelize sample-wise. 1 per cpu
  -g G, -genome G       Reference genome build [hg19, hg38]
  -pcrfree              GC content normalization for PCR free chemistries
  -M                    bwa mem -M compatibility. Split-reads flagged as secondary instead of supplementary
  -s S, -seed S         Preprocessing integer seed for genome shuffling
  -o O, -out O          Output
  -merge                Merge SV after genotyping
  -min-ovr MIN_OVR      Minimum reciprocal overlap for merging SVs [0.8]
  -pre PRE              Preprocessing output directory
  -feats FEATS          Feature extraction output directory

classifier arguments:
  -load-clf LOAD_CLF    Add custom classifiers. -load-clf <clf.JSON>
  -clf CLF              Specify classifiers for genotyping [default]

config arguments:
  -hg19 HG19            hg19 FASTA
  -hg38 HG38            hg38 FASTA
```

If you get this error: `Error detail: Resource temporarily unavailable` there is not enough memory to run SV<sup>2</sup> in your shell.

---
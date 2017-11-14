# Tutorial
---
## Synopsis 

In this tutorial you will find instructions for

* SV<sup>2</sup> execution
* Joint genotyping
* Merging divergent breakpoints

The version of SV<sup>2</sup> used in this guide is `v1.4.0`. You can find the source package under the [Release](https://github.com/dantaki/SV2/releases) tab

---

## Tutorial Steps

1. [Install SV<sup>2</sup>](Tutorial#install-sv2)
2. [Download Tutorial Files](Tutorial#download-tutorial-files)
3. [Run SV<sup>2</sup>](Tutorial#run-sv2)
4. [Joint Genotyping](Tutorial#joint-genotyping)
5. [Merge divergent breakpoints]()

* [SV<sup>2</sup> Guidlines]()

---

## 1. Install SV<sup>2</sup>

```
$ pip install https://github.com/dantaki/SV2/releases/download/sv2v1.4.0/sv2-1.4.0.tar.gz
```

#### 1.1 Obtain hg19 FASTA file

Skip the commands below if you already have an indexed hg19 FASTA file
```
$ wget ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/technical/reference/human_g1k_v37.fasta.gz
$ gunzip human_g1k_v37.fasta.gz

# index FASTA
$ samtools faidx human_g1k_v37.fasta
```

#### 1.2 Configure SV<sup>2</sup>

```
$ sv2 -hg19 /full/path/to/human_g1k_v37.fasta
``` 

--- 

## 2. Download Tutorial Files

```
$ wget http://downloads.sourceforge.net/project/sv2/sv2_tutorial.zip
$ unzip sv2_tutorial.zip
$ cd sv2_tutorial/
```

### Tutorial Files

* `HG00096_sub.bam`
  * Down-sampled low coverage Illumina Paired-End WGS from the 1000 Genomes Project [BWA-MEM](https://github.com/lh3/bwa) to hg19. 

* `1kgp_phase3_v8_sub.vcf`
  * A random selection of 1000 deletions and duplications from the 1000 Genomes Project [phase 3 release](ftp://ftp-trace.ncbi.nlm.nih.gov/1000genomes/ftp/phase3/integrated_sv_map/) 

* `HG00096_sub.vcf.gz`
  * Variants were called with [FreeBayes](https://github.com/ekg/freebayes)using the down-sampled BAM file. The VCF file was compressed with [bgzip](http://www.htslib.org/doc/tabix.html) and indexed with [tabix](http://www.htslib.org/doc/tabix.html)

* `HG00096.ped`
  * [plink PED file](http://zzz.bwh.harvard.edu/plink/data.shtml#ped) 

---

## 3. Run SV<sup>2</sup>

```
$ sv2 -i HG00096_sub.bam -v 1kgp_phase3_v8_sub.vcf -snv HG00096_sub.vcf.gz -p HG00096.ped -o HG00096_sv2
```

[Preprocessing output](https://github.com/dantaki/SV2/wiki/output#preprocessing-output) located in `sv2_preprocessing/HG00096_sv2_preprocessing.txt`

[Features](https://github.com/dantaki/SV2/wiki/Output#feature-output) located in `sv2_features/HG00096_sv2_features.txt`

[Genotypes](https://github.com/dantaki/SV2/wiki/Output#vcf-output) located in `sv2_genotypes/HG00096_sv2.vcf`


Here's the STDOUT for the command above on my device

```
$ sv2 -i HG00096_sub.bam -v 1kgp_phase3_v8_sub.vcf -snv HG00096_sub.vcf.gz -p HG00096.ped -o HG00096_sv2 -M 

    sv2 version:1.4.0    report bugs to <dantaki at ucsd dot edu>       error messages located in /home/atreus/sv2_tutorial/sv2.err
    ************************************************
     PREPROCESSING COMPLETE <time elapsed: 0:01:00>
    ************************************************
    *****************************************************
     FEATURE EXTRACTION COMPLETE <time elapsed: 0:01:10>
    *****************************************************
    *********************************************
     GENOTYPING COMPLETE <time elapsed: 0:01:22>
    *********************************************
```

---

## 4. Joint Genotyping
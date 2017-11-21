---
## Synopsis 

In this tutorial you will find instructions for

* SV<sup>2</sup> execution
* Constructing a genotype matrix
* Merging divergent breakpoints

The version of SV<sup>2</sup> used in this guide is `v1.4.0`. You can find the source package under the [Release](https://github.com/dantaki/SV2/releases) tab

---

## Tutorial Steps

1. [Install SV<sup>2</sup>](Tutorial#1-install-sv2)
2. [Download Tutorial Files](Tutorial#2-download-tutorial-files)
3. [Run SV<sup>2</sup>](Tutorial#3-run-sv2)
4. [Make a Genotype Matrix](Tutorial#4-genotype-matrix)
5. [Merge divergent breakpoints](Tutorial#5-merge-divergent-breakpoints)

* [SV<sup>2</sup> Guidelines](Tutorial#sv2-guidelines)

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
$ wget https://github.com/dantaki/SV2/releases/download/sv2v1.4.0/sv2_tutorial.zip
$ unzip sv2_tutorial.zip
$ cd sv2_tutorial/
```

### Tutorial Files

* `HG00096_sub.bam`
  * Down-sampled low coverage Illumina Paired-End WGS from the 1000 Genomes Project [BWA-MEM](https://github.com/lh3/bwa) to hg19. 

* `1kgp_phase3_tutorial.vcf`
  * A random selection of deletions and duplications from the 1000 Genomes Project [phase 3 release](ftp://ftp-trace.ncbi.nlm.nih.gov/1000genomes/ftp/phase3/integrated_sv_map/) 

* `HG00096_sub.vcf.gz`
  * Variants were called with [FreeBayes](https://github.com/ekg/freebayes) using the down-sampled BAM file. The VCF file was compressed with [bgzip](http://www.htslib.org/doc/tabix.html) and indexed with [tabix](http://www.htslib.org/doc/tabix.html)

* `HG00096.ped` and `1kgp.ped`
  * [plink PED file](http://zzz.bwh.harvard.edu/plink/data.shtml#ped) 

* `sv2_tutorial_features/`
  * directory containing features from 26 high coverage genomes from the 1000 Genomes Project

* `lumpy.bed` and `manta.bed` 
   * A selection of [LUMPY](https://github.com/arq5x/lumpy-sv) and [Manta](https://github.com/Illumina/manta) predictions to merge
---

## 3. Run SV<sup>2</sup>

```
$ sv2 -i HG00096_sub.bam \
      -v 1kgp_phase3_tutorial.vcf \
      -snv HG00096_sub.vcf.gz \
      -p HG00096.ped \
      -o HG00096_sv2
```

**Note**: This tutorial is merely an example. The BAM file has been down-sampled to low depths (<1x) inadequate for genotyping. 

[Preprocessing output](https://github.com/dantaki/SV2/wiki/output#preprocessing-output) located in `sv2_preprocessing/HG00096_sv2_preprocessing.txt`

[Features](https://github.com/dantaki/SV2/wiki/Output#feature-output) located in `sv2_features/HG00096_sv2_features.txt`

[Genotypes](https://github.com/dantaki/SV2/wiki/Output#vcf-output) located in `sv2_genotypes/HG00096_sv2.vcf`


Here's the STDOUT for the command above on my device

```
$ sv2 -i HG00096_sub.bam -v 1kgp_phase3_tutorial.vcf -snv HG00096_sub.vcf.gz -p HG00096.ped -o HG00096_sv2

    sv2 version:1.4.0    report bugs to <dantaki at ucsd dot edu>       error messages located in sv2_tutorial/sv2.err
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

## 4. Genotype Matrix

Refer to the [Guidelines](Tutorial#sv2-guidelines) for recommendations for creating a genotype matrix. 

Squaring off the genotype matrix requires features from multiple samples, resulting in a VCF of genotypes for each sample. 

The files in `sv2_tutorial_features` are features from a selection of SV calls from the 1000 Genomes phase 3 call set produced from 26 samples from the 1000 Genomes.
 
```
$ sv2 -feats sv2_tutorial_features/ -v 1kgp_phase3_tutorial.vcf -p 1kgp.ped -o 1kgp_sv2
```

This step does not require BAM files, but concatenates features from previous SV<sup>2</sup> runs. 

---

## 5. Merge Divergent Breakpoints

Merge SV calls from [LUMPY](https://github.com/arq5x/lumpy-sv) and [Manta](https://github.com/Illumina/manta).

Genotypes for this section are merely examples. The alignment file is down-sampled to depths (<1x) inadequate for genotyping. 

**Note:** we pass the `pre sv2_preprocessing` option to skip preprocessing. 

```
# default merging 

$ sv2 -i HG00096_sub.bam \
      -b lumpy.bed manta.bed \
      -snv HG00096_sub.vcf.gz \
      -p HG00096.ped \
      -o HG00096_merged \
      -merge \
      -pre sv2_preprocessing/
```

By default, breakpoints with 80% reciprocal overlap or greater to each other are merged. The variant with the highest median ALT genotype likelihood is retained. 

```
# merge breakpoints with 95% reciprocal overlap

$ sv2 -i HG00096_sub.bam \
      -b lumpy.bed manta.bed \
      -snv HG00096_sub.vcf.gz \
      -p HG00096.ped \
      -o HG00096_95merged \
      -min-ovr 0.95 
      -pre sv2_preprocessing/ -feats sv2_features/
```
**Note:** we pass the `-feats sv2_features/` option to skip feature extraction 

Quick check of the output 

```
# print number of variants 

$ grep -P "^chr1" sv2_genotypes/HG00096_merged.vcf | wc -l
    352
$ grep -P "^chr1" sv2_genotypes/HG00096_95merged.vcf | wc -l
    361
```

We have more variants merged with the less stringent 80% overlap requirement. 

## SV<sup>2</sup> Guidelines

We recommend users to genotype SVs for one sample at a time. Multiple samples can be combined at a later time, without the need for BAM files. 

For joint genotyping, the user can combine SV calls from multiple samples and genotype SVs with SV<sup>2</sup> one sample at a time. Then run `$ sv2 -b my-svs.bed -feats all_features/ -p my.ped -o joint_sv2_genotypes` 

`all_features/` contains SV<sup>2</sup> feature output from all samples. 



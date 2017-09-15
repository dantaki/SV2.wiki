## Overview

Run SV<sup>2</sup> to genotype SV called on chromosome 21 in two samples from the [1000Genomes Project](http://www.internationalgenome.org/). 

1. [Install SV<sup>2</sup>](Tutorial#install-sv2)
2. [Download Tutorial Files](Tutorial#download-tutorial-files)
3. [Generate Sample Information Input](Tutorial#generate-sample-information-input)
4. [Genotype SV](Tutorial#genotype-sv)
   * [genotype individual samples](Tutorial#run-sv2-for-individual-samples)
   * [genotype multiple samples](Tutorial#run-sv2-for-multiple-samples)
   * [genotype samples in parallel](Tutorial#parallelize-by-sample)
   * [skip preprocessing](Tutorial#genotype-sv-skip-preprocessing)
   * [skip feature extraction](Tutorial#genotype-sv-skip-feature-extraction)

---

## Install SV<sup>2</sup>


```
$ pip install https://github.com/dantaki/SV2/releases/download/sv2v1.3.2/sv2-1.3.2.tar.gz
```

A hg19 FASTA file is required to complete this tutorial.
```
$ wget ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/technical/reference/human_g1k_v37.fasta.gz
$ gunzip human_g1k_v37.fasta.gz

# index FASTA
$ samtools faidx human_g1k_v37.fasta

# configure SV<sup>2</sup>
$ sv2 -hg19 /full/path/to/human_g1k_v37.fasta
``` 

--- 

## Download Tutorial Files

```
$ wget http://downloads.sourceforge.net/project/sv2/sv2_tutorial.zip
$ unzip sv2_tutorial.zip
$ cd sv2_tutorial/
```

### Tutorial Files

##### Alignments 
* HG00096_chr21_sub.bam 
* HG00096_chr21_sub.bam.bai
* HG01051_chr21_sub.bam
* HG01051_chr21_sub.bam.bai

Included in the tutorial are down-sampled (10%) BAM files aligned using [BWA-MEM](https://github.com/lh3/bwa) to hg19. 

**Note:** since the BAM files are down-sampled, this tutorial is merely an example on how to execute SV<sup>2</sup>

##### SNV VCFs
* HG00096_chr21.vcf.gz
* HG00096_chr21.vcf.gz.tbi
* HG01051_chr21.vcf.gz
* HG01051_chr21.vcf.gz.tbi

Included are SNV calls produced with [GATK Haplotype Caller](https://software.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_gatk_tools_walkers_haplotypecaller_HaplotypeCaller.php). The VCFs are [bgzipped and tabix indexed](http://www.htslib.org/doc/tabix.html). SNV calls were generated using high coverage alignments not the subsampled alignments.

##### SV Predictions to Genotype
* chr21_forestSV.bed
* ALL.wgs.integrated_sv_map_v1.20130502.chr21.sv.genotypes.vcf

[ForestSV](https://sites.google.com/site/sebatlab/software-data) deletion and duplication predictions are provided in BED format. 

[1000 Genomes Phase 3 integrated SV](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/phase3/integrated_sv_map) calls are included in VCF format. 

##### Input Script
* make_sv2_input.py

---

## Generate Sample Information Input

```
$ python make_sv2_input.py
$ ls *sv2_input.txt

    HG00096_sv2_input.txt
    HG01051_sv2_input.txt
    sv2_input.txt # contains both samples
```
---

## Genotype SV

### Run SV<sup>2</sup> for individual samples

```
$ sv2 -i HG00096_sv2_input.txt -b chr21_forestSV.bed -M -o HG00096_sv2
$ sv2 -i HG01051_sv2_input.txt -b chr21_forestSV.bed -M -o HG01051_sv2
```

**Note**: supply the `-M` option since the BAM files were aligned with the [legacy `bwa mem -M` option](https://github.com/dantaki/SV2/wiki/Options#bwa-mem--m-compatibility) that flags split-reads as secondary.

### Run SV<sup>2</sup> for multiple samples

```
$ sv2 -i sv2_input.txt -b chr21_forestSV.bed -M -o sv2_forestSV
```

### Parallelize by Sample

When given multiple samples, SV<sup>2</sup> can run samples in parallel reducing run time.

```
# parallelize 2 samples at a time
$ sv2 -i sv2_input.txt -b chr21_forestSV.bed -M -c 2 -o sv2_forestSV
```

### Genotype SV: Skip Preprocessing

Skipping preprocessing allows the user to genotype a different set of SVs with the same samples.

**Note:bangbang:** Feature files will be replaced if not saved!

```
# move ForestSV features to another location, if you generated them
$ mv sv2_features/ sv2_forestSV_features/

$ sv2 -i HG00096_sv2_input.txt -v ALL.wgs.integrated_sv_map_v1.20130502.chr21.sv.genotypes.vcf -M -pre sv2_preprocessing/ -o HG00096_1KGP
$ sv2 -i HG01051_sv2_input.txt -v ALL.wgs.integrated_sv_map_v1.20130502.chr21.sv.genotypes.vcf -M -pre sv2_preprocessing/ -o HG01051_1KGP
```

### Genotype SV: Skip Feature Extraction

Skipping feature extraction allows users to combine genotypes from multiple samples. This is useful for those who wish to create a large genotype matrix. 

```
$ sv2 -i sv2_input.txt -v ALL.wgs.integrated_sv_map_v1.20130502.chr21.sv.genotypes.vcf -pre sv2_preprocessing/ -feats sv2_features/ -M -o 1kgp_sv2
```

Output is located in `sv2_genotypes/`
## Tutorial

### Overview
Run SV<sup>2</sup> to genotype SV called on chromosome 21 in two samples from the [1000Genomes Project](http://www.internationalgenome.org/). 

Included in the tutorial are down-sampled (10%) BAM files aligned using [BWA-MEM](https://github.com/lh3/bwa) to hg19. 

**Note:** since the BAM files are down-sampled, this tutorial is merely an example on how to execute SV<sup>2</sup>

Also included are SNV calls produced with [GATK Haplotype Caller](https://software.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_gatk_tools_walkers_haplotypecaller_HaplotypeCaller.php). The VCFs are [bgzipped and tabix indexed](http://www.htslib.org/doc/tabix.html). SNV calls were generated using high coverage alignments not the subsampled alignments.
 
[ForestSV](https://sites.google.com/site/sebatlab/software-data) deletion and duplication predictions are provided in BED format. 

[1000 Genomes Phase 3 integrated SV](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/phase3/integrated_sv_map) calls are included in VCF format. 

A hg19 FASTA file is required to complete this tutorial.

```
wget http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/human_g1k_v37.fasta.gz
gunzip human_g1k_v37.fasta.gz

# index FASTA
samtools faidx human_g1k_v37.fasta

# configure SV<sup>2</sup>
sv2 -hg19 human_g1k_v37.fasta
``` 

**Ensure you have properly [installed](#installation) and [tested](#check-installation) SV<sup>2</sup> before starting the tutorial.**

### Download Tutorial Files

```
wget http://downloads.sourceforge.net/project/sv2/sv2_tutorial.zip
unzip sv2_tutorial.zip
cd sv2_tutorial/
```

#### Tutorial Files

##### Alignments 
* HG00096_chr21_sub.bam 
* HG00096_chr21_sub.bam.bai
* HG01051_chr21_sub.bam
* HG01051_chr21_sub.bam.bai

##### SNV VCFs
* HG00096_chr21.vcf.gz
* HG00096_chr21.vcf.gz.tbi
* HG01051_chr21.vcf.gz
* HG01051_chr21.vcf.gz.tbi

##### SV Predictions to Genotype
* chr21_forestSV.bed
* ALL.wgs.integrated_sv_map_v1.20130502.chr21.sv.genotypes.vcf

##### Input Script
* make_sv2_input.py

### Generate Input

`make_sv2_input.py` is executed in the `sv2_tutorial/` directory. It will generate the sample input files used in this tutorial.

```
python make_sv2_input.py
ls *sv2_input.txt

# HG00096_sv2_input.txt
# HG01051_sv2_input.txt
# sv2_input.txt
```
### Genotype SV

#### Standard Usage

##### Run SV<sup>2</sup> for individual samples

```
sv2 -i HG00096_sv2_input.txt -b chr21_forestSV.bed -M -o HG00096_sv2
sv2 -i HG01051_sv2_input.txt -b chr21_forestSV.bed -M -o HG01051_sv2
```

**Note**: since the BAM files were algined with bwa mem with the legacy `-M` option that flags split-reads as secondary, supply the `-M` flag to SV<sup>2</sup>

##### Run SV<sup>2</sup> for multiple samples

```
sv2 -i sv2_input.txt -b chr21_forestSV.bed -M -o sv2_forestSV
```

##### Parallelize by Sample

When given multiple samples, SV<sup>2</sup> can run samples in parallel reducing run time.

```
sv2 -i sv2_input.txt -b chr21_forestSV.bed -M -c 2 -o sv2_forestSV
```

#### Genotype SV: Skip Preprocessing

Skipping preprocessing allows the user to genotype another set of SVs with the same samples.

**Note:** Unless you move the features files to another location they will be replaced!

```
# move ForestSV features to another location, if you generated them

mv sv2_features/ sv2_forestSV_features/

sv2 -i HG00096_sv2_input.txt -v ALL.wgs.integrated_sv_map_v1.20130502.chr21.sv.genotypes.vcf -M -pre sv2_preprocessing/ -o HG00096_1KGP
sv2 -i HG01051_sv2_input.txt -v ALL.wgs.integrated_sv_map_v1.20130502.chr21.sv.genotypes.vcf -M -pre sv2_preprocessing/ -o HG01051_1KGP
```

#### Genotype SV: Skip Feature Extraction

Skipping feature extraction allows users to combine genotypes from multiple samples. This is useful for those who wish to create a large genotype matrix. 

```
sv2 -i sv2_input.txt -v ALL.wgs.integrated_sv_map_v1.20130502.chr21.sv.genotypes.vcf -pre sv2_preprocessing/ -feats sv2_features/ -M -o 1kgp_sv2
```
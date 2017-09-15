The SV<sup>2</sup> command requires two input files: sample information and a list of SVs to genotype. The sample information input file contains paths to BAM and VCF files. 

A FASTA file for hg19 or hg38 is required for SV<sup>2</sup> to run. Refer to the [config](#configure) section for details.  

---

## Sample Information

```
-i|-in    PATH        Sample information file
```
#### Required format for sample information file
ID | BAM PATH | VCF PATH | Gender [M/F]
--- | --- | --- | ---
NA12878 | /bam/NA12878.bam | /vcf/NA12878_SNVs.vcf.gz | F
HG00096 | /bam/HG00096.bam | /vcf/HG00096_SNVs.vcf.gz | M

The sample information file must be tab or space delimited with four columns. Failure to format this file correctly will result in a `Segmentation Fault`.

Each row of the file corresponds to a sample. The sample information file can contain multiple samples. Samples can be processed in parallel given `[-c|-cpu NUMBER_OF_THREADS]`. 

The first column is the sample identifier. The second and third columns are the full path to the BAM and SNV VCF file for that sample. 

The SNV VCF can contain multiple samples, but the input sample identifier must uniquely match an ID in the SNV VCF header.

The final column encodes the gender. Either a character `[M|F]` or an integer `[1|2]` is recognized. Integer encoding for gender is the same as PLINK fam files: 1 for male, 2 for female. Unknown genders are not supported. The purpose of including gender is to properly normalize coverage for males on sex chromosomes. 
 
### BAM

BAM files must contain supplementary alignment tags (SA) that flag chimeric reads (split-reads). Without SA tags, SV<sup>2</sup> will not genotype variants well.

BAM files must also be indexed with the `.bai` file in the same directory as the BAM file. 

### SNV VCF

SNV VCF files must contain allele depth encoded as either `AD` or `DPR` in the format column. Additionally, VCF files must be compressed with [bgzip](http://www.htslib.org/doc/tabix.html) and indexed with [tabix](http://www.htslib.org/doc/tabix.html). 

---

## SV Input

```
[-b | -bed]    ...        BED file(s)
```
```
[-v | -vcf]    ...        VCF file(s)
```

SV<sup>2</sup> requires either BED or VCF files of deletions and duplications.

Users can submit multiple BED or VCF files, separating each file with a space 

```
sv2 -i in.txt -b del.bed dup.bed ... -v del.vcf ...
```

### BED Input

BED files must be either space or tab delimited with at least four columns, extra columns are ignored. SV type must be contain either `DEL` or `DUP`.

#### Required format for BED files
CHROM | START | END | SV TYPE
---- | ---- | ----- | -----
chr1 | 100 | 200 | DEL_ALU
chr1 | 500 | 1000 | DUP

Failure to format this file correctly will result in a warning or Segmentation Fault. See [Troubleshooting](#troubleshooting)

### VCF Input

SV<sup>2</sup> only supports uncompressed VCF files. VCF files must contain both `END=` and `SVTYPE=` in the INFO column. `SVTYPE=` must contain either `DEL` or `DUP`.

---

## FASTA

SV<sup>2</sup> requires a FASTA file in either hg19 (GRCh37) or hg38 for GC content correction. 
 
* [hg38 FASTA](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/GRCh38_reference_genome/GRCh38_full_analysis_set_plus_decoy_hla.fa)

* [hg19 FASTA](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/human_g1k_v37.fasta.gz)

Configure SV<sup>2</sup> with `sv2 -hg19 <hg19.fasta> -hg38 <hg38.fasta>`

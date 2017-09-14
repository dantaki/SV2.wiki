---

* [Input Arguments](Options#input-arguments)
* [Genotype Arguments](Options#genotype-arguments)
* [Classifier Arguments](Options#classifier-arguments)
* [Config Arguments](Options#config-arguments)

---

## Input Arguments

### Sample Information 

*Required*

```
-i | -in    FILE        Sample information [ID, BAM-PATH, VCF-PATH, GENDER]
```

The [sample information](https://github.com/dantaki/SV2/wiki/input#sample-information) file is required by SV<sup>2</sup>. 

The sample information file must be either tab or space delimited and must contain four columns. Each line contains one sample to be genotyped by SV<sup>2</sup>.

Multiple samples can be run in parallel with the `-c | -cpu` argument.  

### SV files

SV<sup>2</sup> can take multiple files containing SV predictions as input. BED and VCF files are supported. 

#### BED 

```
-b | -bed    ...        BED file(s) of SVs
```

One or more BED files can be passed to SV<sup>2</sup>, separating by a space. 
```
$ sv2 -i in.txt -b del.bed dup.bed 
```

BED files are either space or tab delimited, formatted as `CHROM START END SVTYPE`.

Details on the required [BED format](https://github.com/dantaki/SV2/wiki/input#bed-input)

#### VCF

```
-v | -vcf    ...        VCF file(s) of SVs
```
One or more VCF file can be passed to SV<sup>2</sup>, separating by a space. 

VCF files are tab delimited, `END=` and `SVTYPE=` are required in the `INFO` column.

Details on the required [VCF format](https://github.com/dantaki/SV2/wiki/input#vcf-input)

### Genotype Arguments

#### Parallelization

```
-c | -cpu    INT        Parallelize sample-wise: 1 per CPU [1]
```

Given more than one sample in the sample information input, SV<sup>2</sup> can perform preprocessing and feature extraction in parallel. A subprocess is created for each sample. The 
|Genotype Arguments | Description
| ----------------- | -------------
-c \| -cpu | Parallelize sample-wise. 1 per CPU 
-g \| -genome | Reference genome build [hg19, hg38]. Default: hg19
-pcrfree | GC content normalization for PCR-free libraries
-M | bwa mem -M compatibility. Split-reads flagged as secondary instead of supplementary
-s \| -seed | Random seed for genome shuffling in preprocessing. Default: 42
-o \| -out | Output name
-merge | Merge SV after genotyping
-min-ovr | Minimum reciprocal overlap for merging SVs [0.8]
-pre | Preprocessing output directory. *Skips preprocessing*
-feats | Feature output directory. *Skips feature extraction*

### Classifier Arguments

|Classifier Arguments | Description |
|---------------------| ----------- |
| -load-clf           | Add custom classifiers. `-load-clf <clf.JSON>`
| -clf                | Specify classifiers for genotyping [default] 

### Configure Arguments
| Configure Arguments | Description |
| ---------------- | ---------- |
| -hg19 | hg19 FASTA file | 
| -hg38 | hg38 FASTA file |
---
* [Help](Options#help)
  * [`-h, -help`](Options#help)
* [Input Arguments](Options#input-arguments)
  * [`-i, -bam`](Options#bam)
  * [`-b, -bed`](Options#bed)
  * [`-v, -vcf`](Options#vcf)
  * [`-snv`](Options#snv)
  * [`-p, -ped`](Options#ped)
* [Genotype Arguments](Options#genotype-arguments)
  * [`-g, -genome`](Options#reference-genome)
  * [`-pcrfree`](Options#pcrfree-libraries)
  * [`-M`](Options#bwa-mem--m-compatibility)
  * [`-merge`](Options#merging-divergent-breakpoints)
  * [`-min-ovr`](Options#minimum-reciprocal-overlap-for-merging)
  * [`-pre`](Options#skip-preprocessing)
  * [`-feats`](Options#skip-feature-extraction)
* [Classifier Arguments](Options#classifier-arguments)
  * [`-load-clf`](Options#load-a-new-classifier)
  * [`-clf`](Options#genotype-with-a-new-classifier)
* [Config Arguments](Options#config-arguments)
  * [`-hg19`](Options#hg19-fasta)
  * [`-hg38`](Options#hg38-fasta)
  * [`-mm10`](Options#mm10-fasta)
* [Optional Arguments](Options#optional-arguments)
  * [`-T, -tmp-dir`](Options#temporary-directory)
  * [`-s, -seed`](Options#seed)
  * [`-o, -out`](Options#output)

---
## Help

```
-h | --help         show this help message and exit
```

```
$ sv2 --help

Support Vector Structural Variation Genotyper
Version 1.3.2    Author: Danny Antaki <dantaki@ucsd.edu>    github.com/dantaki/SV2

optional arguments:
  -h, --help            show this help message and exit

input arguments:
  -i I, -in I           Tab or space delimited input [ID, BAM-PATH, VCF-PATH, M/F]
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

---

## Genotype Arguments

### Parallelization

```
-c | -cpu    INT        Parallelize sample-wise: 1 per CPU [1]
```

Given more than one sample in the sample information input, SV<sup>2</sup> can perform preprocessing and feature extraction in parallel. Each subprocess operates on one sample, this is limited by the number of cores on a CPU. 

By default SV<sup>2</sup> will run each sample serially. Note that SV<sup>2</sup> does not parallelize across chromosomes.

### Reference Genome

```
-g | -genome    STR        Reference genome build [hg19, hg38]. Default: hg19
```

Accepted reference genome builds for SV<sup>2</sup> are hg19 (GRCh37) or hg38 (GRCh38). Accepted command line argument strings are either `hg19` or `hg38`.

### PCRfree Libraries

```
-pcrfree        GC content normalization for PCRfree libraries
```

SV<sup>2</sup> performs a GC content normalization for coverage estimates adapted from [CNVator](https://github.com/abyzovlab/CNVnator). Supply this flag if the samples in the sample information list were sequenced with PCRfree chemistries. 

By default this flag is off and SV<sup>2</sup> assumes samples were sequenced with PCR protocols. 

### bwa mem -M compatibility 

```
-M        bwa mem -M compatibility. Split-reads flagged as secondary instead of supplementary 
```

SV<sup>2</sup> can accommodate legacy alignments with chimeric reads flagged as secondary. Pass the `-M` flag if samples in the sample information file were aligned with `bwa mem -M`. 

By default SV<sup>2</sup> assumes chimeric reads are flagged as supplementary (`-M` is off). 

### Random Seed

```
-s | -seed    INT        Random seed for genome shuffling in preprocessing [42]
```  

During preprocessing, SV<sup>2</sup> randomly selects reads from each chromosome to generate basic alignment statistics. The random seed is set at 42. 

### Output

```
-o | -out    STR        Output name
```

Prefix for the output files in `sv2_genotypes/`

### Merging Divergent Breakpoints

```
-merge        Merge SV after genotyping
```

SV<sup>2</sup> can merge breakpoints that are reciprocally overlapping by 80% (by default). This step is done reciprocally until no more SVs can be merged. The SV position with the maximum ALT genotype likelihood is retained. 

By default SV<sup>2</sup> does not merge breakpoints. 

### Minimum Reciprocal Overlap for Merging

```
-min-ovr    FLOAT        Minimum reciprocal overlap for merging SVs [0.8]
``` 

Users can define the minimum reciprocal overlap required for merging SVs after genotyping. The `-merge` flag is not required if `-min-ovr` option is passed. 

### Skip Preprocessing

```
-pre    PATH        Preprocessing output directory. Skips preprocessing
```

Users can skip preprocessing by passing the path of the `sv2_preprocessing/` directory  to the `-pre` argument. Doing this will instruct SV<sup>2</sup> to load the values in `sv2_preprocessing/` skipping this step. This is useful if users wish to genotype a different set of variants in previously processed samples. 

### Skip Feature Extraction

```
-feats    PATH        Feature output directory. Skips feature extraction
``` 

Passing the path of the `sv2_features/` to the `-feats` argument will skip this step. This is useful for users that wish to generate a genotype matrix containing multiple samples. [An example of skipping feature extraction.](https://github.com/dantaki/SV2/wiki/Tutorial#genotype-sv-skip-feature-extraction)

---

## Classifier Arguments

### Load a New Classifier

```
-load-clf    PATH        Add custom classifiers. `-load-clf <clf.JSON>`
```

SV<sup>2</sup> can incorporate new classifiers for genotyping. Packaged with SV<sup>2</sup> is a guide on [training new classifiers](https://github.com/dantaki/SV2/blob/master/sv2/training/sv2_training.ipynb). The output of this guide is a JSON file containing paths to the new classifier. 

Pass the JSON file to the `-load-clf` argument to add more classifiers to SV<sup>2</sup>. More details are located in the [Training](https://github.com/dantaki/SV2/wiki/training#adding-new-classifiers-to-sv2) section of the User Guide.

### Genotype with a New Classifier

```
-clf    STR        Specify classifers for genotyping [default]
``` 

After loading a new classifier, specify the name of the classifier in the `-clf` argument to genotype variants with that classifier. The original classifier from SV<sup>2</sup> is named `default`, and this is the default classifier. 

---

## Config Arguments

Before genotyping, users have to supply the full path to FASTA files for SV<sup>2</sup>. At least one FASTA file is required for SV<sup>2</sup> to run. Configuration needs only to be executed once or updated if the FASTA paths change. 

### hg19 FASTA

```
-hg19    PATH        hg19 FASTA file
``` 

`-hg19` takes the full path to a faidx indexed FASTA file for the hg19 (GRCh37) reference build. 

### hg38 FASTA

```
-hg38    PATH        hg38 FASTA file
```
`-hg38` takes the full path to a faidx indexed FASTA file for the hg38 (GRCh38) reference build. 
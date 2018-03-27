---
* [Help](Options#help)
  * [`-h, -help`](Options#help)

---

* [Input Arguments](Options#input-arguments)
  * [`-i, -bam`](Options#bam)
  * [`-b, -bed`](Options#bed)
  * [`-v, -vcf`](Options#vcf)
  * [`-snv`](Options#snv-vcf)
  * [`-p, -ped`](Options#ped)

---

* [Genotype Arguments](Options#genotype-arguments)
  * [`-g, -genome`](Options#reference-genome)
  * [`-pcrfree`](Options#pcrfree-libraries)
  * [`-M`](Options#bwa-mem--m-compatibility)
  * [`-merge`](Options#merging-divergent-breakpoints)
  * [`-min-ovr`](Options#minimum-reciprocal-overlap-for-merging)
  * [`-no-anno`](Options#genotype-without-annotating)
  * [`-pre`](Options#skip-preprocessing)
  * [`-feats`](Options#skip-feature-extraction)

---

* [Classifier Arguments](Options#classifier-arguments)
  * [`-load-clf`](Options#load-a-new-classifier)
  * [`-clf`](Options#genotype-with-a-new-classifier)

---

* [Config Arguments](Options#config-arguments)
  * [`-download`](Options#download)
  * [`-hg19`](Options#hg19-fasta)
  * [`-hg38`](Options#hg38-fasta)
  * [`-mm10`](Options#mm10-fasta)

---

* [Optional Arguments](Options#optional-arguments)
  * [`-L, -log`](Options#log-file)
  * [`-T, -tmp-dir`](Options#temporary-directory)
  * [`-s, -seed`](Options#random-seed)
  * [`-O, -odir`](Options#output-path)
  * [`-o, -out`](Options#output)

---

## Help

```
-h | --help         show this help message and exit
```
Display help message

---

## Input Arguments

*Required*

### BAM

```
-i, -bam    ...    BAM file(s)
```

More than one BAM file can be passed to SV<sup>2</sup>, separating by a space

```
$sv2 -i HG00096.bam NA12878.bam ...
```
[Details for BAM files](https://github.com/dantaki/SV2/wiki/input#bam).

### SV files

SV<sup>2</sup> can take multiple files containing SV predictions as input. BED and VCF files are supported. 

#### BED 
```
-b, -bed    ...    BED file(s) of SVs
```

Multiple BED files can be passed to SV<sup>2</sup>, separating by a space. 
```
$ sv2 -i HG00096.bam -b del.bed dup.bed 
```

BED files are either space or tab delimited, formatted as `CHROM START END SVTYPE`.

Details on the required [BED format](https://github.com/dantaki/SV2/wiki/input#bed-input)

#### VCF
```
-v, -vcf    ...    VCF file(s) of SVs
```
Multiple VCF files can be passed to SV<sup>2</sup>, separating by a space. 

VCF files are tab delimited, `END=` and `SVTYPE=` are required in the `INFO` column.

Details on the required [VCF format](https://github.com/dantaki/SV2/wiki/input#vcf-input)

### SNV VCF
```
-snv    ...    SNV VCF file(s) 
```

SNV calls are required to genotype duplications with imprecise breakpoints. For such variants genotyping considers both coverage and [heterozygous allele ratio](https://github.com/dantaki/SV2/wiki/Introduction#heterozygous-allele-ratio).

VCF files must be compressed with [bgzip](http://www.htslib.org/doc/tabix.html) and indexed with [tabix](http://www.htslib.org/doc/tabix.html).

Multiple VCF files can be passed to SV<sup>2</sup>, separating by a space. 

[Details for SNV VCF files](https://github.com/dantaki/SV2/wiki/input#snv-vcf)

### PED
```
-p, -ped    ...    PED file(s)
```

PED format defined by [plink](http://zzz.bwh.harvard.edu/plink/data.shtml#ped)

Multiple PED files can be passed to SV<sup>2</sup>, separating by a space.

[Details for PED files](https://github.com/dantaki/SV2/wiki/input#ped)
 
 ---


## Genotype Arguments

### Reference Genome

```
-g, -genome    STR    Reference genome build [hg19, hg38, mm10]. Default: hg19
```

Accepted reference genome builds for SV<sup>2</sup> are hg19 (GRCh37), hg38 (GRCh38), or mm10. Accepted command line argument strings are either `hg19`, `hg38`, or `mm10`.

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


### Merging Divergent Breakpoints

```
-merge        Merge SV after genotyping
```

SV<sup>2</sup> can merge breakpoints that are reciprocally overlapping by 80% (by default). This step is done recursively until no more SVs can be merged. The SV position with the maximum ALT genotype likelihood is retained. 

By default SV<sup>2</sup> does not merge breakpoints. 

### Minimum Reciprocal Overlap for Merging

```
-min-ovr    FLOAT    Minimum reciprocal overlap for merging SVs [0.8]
``` 

Users can define the minimum reciprocal overlap required for merging SVs after genotyping. The `-merge` flag is not required if `-min-ovr` option is passed. 

### Genotype without annotating

```
-no-anno        Genotype without annotating        
```

Skip variant annotation with the `-no-anno` flag. By default, SV<sup>2</sup> will [annotate each variant](Output#variant-annotations). 

### Skip Preprocessing

```
-pre    PATH    Preprocessing output directory. Skips preprocessing
```

Users can skip preprocessing by passing the path of the `sv2_preprocessing/` directory  to the `-pre` argument. Doing this will instruct SV<sup>2</sup> to load the values in `sv2_preprocessing/` skipping this step. 

Skipping preprocessing is useful when genotyping a different set of variants. [Example](https://github.com/dantaki/SV2/wiki/Tutorial#5-merge-divergent-breakpoints)

### Skip Feature Extraction

```
-feats    PATH    Feature output directory. Skips feature extraction
``` 

Passing the path of the `sv2_features/` to the `-feats` argument will skip this step. 

Skipping feature extraction does not require BAM or SNV files. Additionally, multiple samples can be passed to [square off a genotype matrix](https://github.com/dantaki/SV2/wiki/Tutorial#4-genotype-matrix). 

[Skipping feature extraction example](https://github.com/dantaki/SV2/wiki/Tutorial#5-merge-divergent-breakpoints)

---

## Classifier Arguments

### Load a New Classifier

```
-load-clf    PATH    Add custom classifiers. `-load-clf <clf.JSON>`
```

SV<sup>2</sup> can incorporate new classifiers for genotyping. Packaged with SV<sup>2</sup> is a guide on [training new classifiers](https://github.com/dantaki/SV2/blob/master/sv2/training/sv2_training.ipynb). The output of this guide is a JSON file containing paths to the new classifier. 

Pass the JSON file to the `-load-clf` argument to add more classifiers to SV<sup>2</sup>. [Details for training](https://github.com/dantaki/SV2/wiki/training#adding-new-classifiers-to-sv2)

### Genotype with a New Classifier

```
-clf    STR    Specify classifiers for genotyping [default]
``` 

After loading a new classifier, specify the name of the classifier in the `-clf` argument to genotype variants with that classifier. The original classifier from SV<sup>2</sup> is named `default`, and this is the default classifier. 

---

## Config Arguments

Download the required resource files

### Download

```
$ sv2 -download
```

Follow the instructions when prompted. You will be asked to download a zipped file ~250MB in size. This contains documents SV<sup>2</sup> uses for filtering and annotation. The default install location is the SV<sup>2</sup> install location.

### FASTA Files

Before genotyping, users have to supply the full path to FASTA files for SV<sup>2</sup>. At least one FASTA file is required for SV<sup>2</sup> to run. Configuration needs only to be executed once or updated if the FASTA paths change. 

### hg19 FASTA

```
-hg19    PATH    hg19 FASTA file
``` 

`-hg19` takes the full path to a faidx indexed FASTA file for the hg19 (GRCh37) reference build. 

### hg38 FASTA

```
-hg38    PATH    hg38 FASTA file
```
`-hg38` takes the full path to a faidx indexed FASTA file for the hg38 (GRCh38) reference build. 

### mm10 FASTA

```
-mm10    PATH    mm10 FASTA file
```

`-mm10` takes the full path to a faidx indexed FASTA file for the mm10 reference build. 

---

## Optional Arguments

### Log File

```
-L, -log    PATH    log file for standard error messages
```

Error messages and warnings are printed to a log file. The default log file outputs to `$WORKING_DIR/sv2.err`

### Temporary Directory

```
-T, -tmp-dir   PATH    directory for temporary files
```

SV<sup>2</sup> generates temporary files that are placed by default in `$WORKING_DIR/sv2_tmp/`

### Random Seed

```
-s, -seed    INT    Random seed for genome shuffling in preprocessing [42]
```  

During preprocessing, SV<sup>2</sup> randomly selects reads from each chromosome to generate basic alignment statistics. The random seed is set at 42. 

### Output Path

```
-O, -odir    PATH    output path, location for sv2 output directories [default: working directory]
```

Path to SV<sup>2</sup> output directories. Default is current working directory. 

---

### Output

```
-o, -out    STR    Output name
```

Prefix for the output files in `sv2_genotypes/`

---
All output is generated in the current working directory. SV<sup>2</sup> generates output files for each stage of genotyping. 

---

## Table of Contents
* [Preprocessing Output](Output#preprocessing-output)
* [Feature Output](Output#feature-output)
* [Genotyping Output](Output#genotyping-output)
  * [Variant Annotation](Output#variant-annotations)
* [Merging SV breakpoints](#merging-svs)
---

## Preprocessing Output

Preprocessing output is located in `sv2_preprocessing/` in the current working directory. Users can skip preprocessing if the output directory is passed to the `-pre` argument. [This is useful for users that wish to genotype a different set of SVs in previously processed samples](https://github.com/dantaki/SV2/wiki/Options#skip-preprocessing) 

#### Example Preprocessing Output
ID | CHROM | COVERAGE_MEDIAN | READ_LENGTH_MEDIAN | INSERT_SIZE_MEDIAN | INSERT_SIZE_MAD | BAM_BP_PARSED | SNP_COVERAGE_MEDIAN | SNP_PARSED
---- | ---- | -------------- | ------------------ | ------------------ | --------------- | ------------- | ------------------- | ----------
HG00096 | chr21 | 5.2 | 250.0 | 449.0 | 109.711 | 6323985 | 45.0 | 61259

---

## Feature Output

Feature output is located in the `sv2_features/` directory in the current working directory. File names are formatted as `$SAMPLE-IID_sv2_features.txt. 

The feature files contain the raw feature information used for genotyping. These features include the following:

* coverage_GCcorrected	
* discordant_ratio
  * ratio of discordant paired-ends to concordant paired-ends
* split_ratio
  * ratio of split-reads to non-split reads
* heterozygous_allele_ratio	
  
Feature extraction can be skipped by passing the path to a directory containing SV<sup>2</sup> feature output to the `-feats` option. 

---

## Genotyping Output

SV<sup>2</sup> outputs genotypes in BED format and VCF format in the `sv2_genotypes/` directory in the current working directory. Output prefix name is defined with the `[-o|-out] OUTPUT_NAME` option, the default output name is `sv2_genotypes`.

### VCF Output

Median Phred-adjusted ALT genotype likelihood scores are located in the `QUAL` column; median REF genotype likelihood scores are located in the `INFO` column prefixed by `REF_GTL=`.

`PASS` in the `FILTER` column represent SV<sup>2</sup> standard filters along with additional filters typically used in SV analysis, such as greater than 50% overlap to segmental duplications.

Stringent filters for *de novo* mutation discovery can be found in the `INFO` column prefixed with `DENOVO_FILTER=`.

Variants that cannot be genotyped are reported as  `./.`.

#### Variant Annotations 
The `INFO` column, SV<sup>2</sup> contains percent overlap to genomic elements commonly used as filters for disease studies, such as

* Assembly gaps
* Centromeres
* RepeatMasker elements
* Segmental Duplications (Low Copy Repeat)
* Short Tandem Repeats (STR)
* Unmappable Regions (hg19 [DAC Blacklist](https://www.encodeproject.org/annotations/ENCSR636HFF/))
* Common SV (hg19/hg38: [1000 Genomes Phase 3](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/phase3/integrated_sv_map/))

`GENES=` lists all overlapping gene elements delimited by pipes `|`. Each element is formatted as `TRANSCRIPT_ID,GENE NAME,ELEMENT`

 * Gene Elements (RefSeq)
     * coding exons (# overlapping / # total coding exons)
     * introns (# overlapping / # total introns)
     * UTR
     * Promoter (+1kb from TSS "upstream_1kb")
     * -1kb TSS ("downstream_1kb") 

For example `chr6:20652811-20771549    DUP    hg19`:
```
GENES=NM_017774,CDKAL1,exon_2/16|NM_017774,CDKAL1,intron_3/15;
```  

### BED Output

BED output does not contain filtering information or annotations that are found in the VCF output. Both BED and VCF output are given the same file name, but with different extensions. The BED extension is `.txt`.

---

## Merging SVs
SV<sup>2</sup> provides the option to merge SV calls. By default this option is off. 

If merging is specified, variants of the same type with >=80% reciprocal overlap are merged. The variant with the highest ALT genotype likelihood is retained. 

Merging is performed recursively until no more variants can be merged.

Users can define the minimum reciprocal overlap with the `-min-ovr <FLOAT>` option. If `-merge` is not required if `-min-ovr` is defined.
```
# merge SV after genotyping
$ sv2 -i in.txt [-b ...] [-v ...] -merge

# merge SV with >50% reciprocal overlap
$ sv2 -i in.txt [-b ...] [-v ...] -min-ovr 0.5
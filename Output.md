## Output

All output is generated in the current working directory. SV<sup>2</sup> generates output files for each stage of genotyping. 

### Preprocessing Output

Preprocessing output is located in `sv2_preprocessing/` in the current working directory. Preprocessing can be skipped if a directory containing SV<sup>2</sup> preprocessing output via the `-pre sv2_preprocessing/` argument. 

##### Example Preprocessing Output

ID | CHROM | COVERAGE_MEDIAN | READ_LENGTH_MEDIAN | INSERT_SIZE_MEDIAN | INSERT_SIZE_MAD | BAM_BP_PARSED | SNP_COVERAGE_MEDIAN | SNP_PARSED
---- | ---- | -------------- | ------------------ | ------------------ | --------------- | ------------- | ------------------- | ----------
HG00096 | chr21 | 5.2 | 250.0 | 449.0 | 109.711 | 6323985 | 45.0 | 61259

### Feature Output

Feature extraction output is located in the `sv2_features/` directory in the current working directory. Feature extraction can be skipped if a directory containing SV<sup>2</sup> feature extraction output via the `-feats sv2_features/` argument. This is useful for merging genotypes for many samples. 

### Genotyping Output

SV<sup>2</sup> outputs genotypes in BED format and VCF format in the `sv2_genotypes/` directory in the current working directory. Output file name is defined with the `[-o|-out] OUTPUT_NAME` option, the default output name is `sv2_genotypes`.

VCF output contains recommended standard filters and stringent filters for *de novo* mutation discovery. 

#### VCF Output

Median Phred-adjusted ALT genotype likelihood scores are located in the `QUAL` column; median REF genotype likelihood scores are located in the `INFO` column prefixed by `REF_GTL=`.

`PASS` in the `FILTER` column represent SV<sup>2</sup> standard filters along with additional filters typically used in SV analysis, such as greater than 50% overlap to segmental duplications.

Stringent filters for *de novo* mutation discovery can be found in the `INFO` column prefixed with `DENOVO_FILTER=`.

Overlap to 1000 Genomes Phase 3 deletions and duplications can be found in the `INFO` column prefixed with `1000G_ID=` and `1000G_OVERLAP=` 

Genic overlap for each SV is recorded in the `INFO` column prefixed with `GENES=`. Transcripts are pipe-delimited with details such as the refGene name delimited by commas. 

Variants that cannot be genotyped are reported as  `./.`.
 
#### BED Output

BED output does not contain filtering information or annotations that are found in the VCF output. Both BED and VCF output are given the same file name, but with different extensions. The BED extension is `.txt`.

## Performance

For details of SV<sup>2</sup> genotyping performance, please refer to the [preprint](http://biorxiv.org/content/early/2017/03/17/113498) : [doi](https://doi.org/10.1101/113498)

### Genotyping Accuracy

![alt text](https://raw.githubusercontent.com/dantaki/SV2/master/png/sv2_auc.png "SV2 Genotyping Accuracy")

SV<sup>2</sup> has superior genotyping accuracy when genotyping the union of SVTyper and Manta SVs. Truth sets were generated from SNV arrays. Please refer to the [preprint](http://biorxiv.org/content/early/2017/03/17/113498) for more details.

### *De Novo* Mutations

![alt text](https://raw.githubusercontent.com/dantaki/SV2/master/png/sv2_fdr.png "SV2 De Novo Filters")

SV<sup>2</sup> provides stringent filters for *de novo* mutation discovery in the output VCF. The filters are located in the `INFO` column as `DENOVO_FILTER=`. SV<sup>2</sup> does not call variants as *de novo*, rather SV<sup>2</sup> `DENOVO_FILTER=` is a guide for filtering putative *de novo* mutations. For more details on how *de novo* filters were constructed please refer to the [preprint](http://biorxiv.org/content/early/2017/03/17/113498).
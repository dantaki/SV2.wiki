### Input Arguments

| Input Arguments | Description 
| ----------------| -----------
-i \| -in       | Sample information [ID, BAM-PATH,VCF-PATH, M/F]
-b \| -bed      | Bed file(s) of SVs
-v \| -vcf      | VCF file(s) of SVs

### Genotype Arguments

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
# Training

*Warning: for advanced users. Knowledge of python and scikit-learn is recommended*

Users are able to retrain the default SV<sup>2</sup> classifiers as well as [training custom supervised classifiers](Training#custom-feature-extraction).

Included in the SV<sup>2</sup> source package are the original training set and a jupyter notebook containing instructions for (re)training. 

## SV<sup>2</sup> Training Set

The default training set is packaged with the source distribution. 

The files are located here after extracting the source package:

```
$ ls sv2-VERSION/sv2/training/1kgp_training_data

1kgp_highcov_del_gt1kb.txt
1kgp_highcov_del_lt1kb.txt         
1kgp_highcov_del_malesexchrom.txt           
1kgp_highcov_dup_snv.txt
1kgp_lowcov_dup_breakpoint.txt
1kgp_lowcov_dup_malesexchrom.txt
```
These files can be used for retraining, detailed in the [training SVM classifiers section](Training#training-svm-classifiers)

## Custom Feature Extraction

`sv2train` is a script designed for advanced users that wish to train genotyping classifiers with their own data. 

Given SV input, SV<sup>2</sup> will generate features for training a new classifier, given user-defined genotype labels.

```
$ sv2train -i <in.txt> [-b ...] [-v ...] -o <sv2>

$ ls sv2_training_features/

   sv2_deletion_gt1kb_training_features.txt
   sv2_deletion_lt1kb_training_features.txt
   sv2_deletion_male_sex_chrom_features.txt
   sv2_duplication_breakpoint_training_features.txt
   ...
```

The header is formatted for the companion [jupyter notebook](https://github.com/dantaki/SV2/blob/master/sv2/training/sv2_training.ipynb)

**VERY IMPORTANT:bangbang:** before training, users have to populate the values in `copy_number`. The default output is `NA` and the expected output for the companion [jupyter notebook](https://github.com/dantaki/SV2/blob/master/sv2/training/sv2_training.ipynb) is the following:

* Biallelic SVs

| copy_number | VCF genotype |
| ----------- | ------------ |
| 0           | 1/1 (DEL:HOM)|
| 1           | 0/1 (DEL:HET)|
| 2           | 0/0 (REF)    |
| 3           | 0/1 (DUP:HET)|
| 4           | 1/1 (DUP:HOM)|

* SVs on Male Sex Chromosomes

| copy_number | VCF genotype |
| ----------- | ------------ |
| 0           | 1 (DEL:ALT)  |
| 1           | 0 (REF)      |
| 2           | 1 (DUP:ALT)  |

Above is tabulated the expected values for `copy_number` in the `sv2train` output. The companion [jupyter notebook](https://github.com/dantaki/SV2/blob/master/sv2/training/sv2_training.ipynb) encodes the genotype labels as copy number for simplicity. This is useful for variants with multiple alleles such as

| REF | ALT | Genotype | copy_number |
| ----| --- | -------- | ----------- | 
| <CN1> | <CN0>,<CN2>  | 2/2 | 4        |
| <CN1> | <CN0>,<CN2>  | 1/2 | 2        |
| <CN1> | <CN2>,<CN3>  | 0/2 | 4        |

ALT = <CN0>,<CN2>; GT = 2/2; copy_number = 4 )
## Training SVM Classifiers

`sv2-VERSION/sv2/training/sv2_training.ipynb`


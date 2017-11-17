For details of SV<sup>2</sup> genotyping performance, please refer to the [preprint](http://biorxiv.org/content/early/2017/03/17/113498) : [doi](https://doi.org/10.1101/113498)

---

## Table of Contents

* [Runtime Performance](Performance#runtime-performance)
* [Genotyping Accuracy](Performance#genotyping-accuracy)
* [*De novo* Mutations](Performance#de-novo-mutations)

---

## Runtime Performance

SV<sup>2</sup> runtime is dependent on the coverage of the alignment file, the number of SVs to genotype, and the lengths of those SVs (longer SVs require more time for feature extraction). Below is an estimate of SV<sup>2</sup> runtime, using randomly shuffled variant positions from the 1000 Genomes phase 3 release. SV<sup>2</sup> was benchmarked on one core of an Intel Xeon E5-2680v3 processor clocked to 2.5GHz, with an estimated available RAM of 20GB.

![alt text](https://raw.githubusercontent.com/dantaki/SV2/master/png/sv2_runtime.png "SV2 Benchmarks")

---

### Genotyping Accuracy

![alt text](https://raw.githubusercontent.com/dantaki/SV2/master/png/sv2_auc.png "SV2 Genotyping Accuracy")

SV<sup>2</sup> has superior genotyping accuracy when genotyping the union of SVTyper and Manta SVs. Truth sets were generated from SNV arrays. Please refer to the [preprint](http://biorxiv.org/content/early/2017/03/17/113498) for more details.

### *De Novo* Mutations

![alt text](https://raw.githubusercontent.com/dantaki/SV2/master/png/sv2_fdr.png "SV2 De Novo Filters")

SV<sup>2</sup> provides stringent filters for *de novo* mutation discovery in the output VCF. The filters are located in the `INFO` column as `DENOVO_FILTER=`. SV<sup>2</sup> does not call variants as *de novo*, rather SV<sup>2</sup> `DENOVO_FILTER=` is a guide for filtering putative *de novo* mutations. For more details on how *de novo* filters were constructed please refer to the [preprint](http://biorxiv.org/content/early/2017/03/17/113498).
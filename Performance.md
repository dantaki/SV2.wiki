## Performance

For details of SV<sup>2</sup> genotyping performance, please refer to the [preprint](http://biorxiv.org/content/early/2017/03/17/113498) : [doi](https://doi.org/10.1101/113498)

### Genotyping Accuracy

![alt text](https://raw.githubusercontent.com/dantaki/SV2/master/png/sv2_auc.png "SV2 Genotyping Accuracy")

SV<sup>2</sup> has superior genotyping accuracy when genotyping the union of SVTyper and Manta SVs. Truth sets were generated from SNV arrays. Please refer to the [preprint](http://biorxiv.org/content/early/2017/03/17/113498) for more details.

### *De Novo* Mutations

![alt text](https://raw.githubusercontent.com/dantaki/SV2/master/png/sv2_fdr.png "SV2 De Novo Filters")

SV<sup>2</sup> provides stringent filters for *de novo* mutation discovery in the output VCF. The filters are located in the `INFO` column as `DENOVO_FILTER=`. SV<sup>2</sup> does not call variants as *de novo*, rather SV<sup>2</sup> `DENOVO_FILTER=` is a guide for filtering putative *de novo* mutations. For more details on how *de novo* filters were constructed please refer to the [preprint](http://biorxiv.org/content/early/2017/03/17/113498).
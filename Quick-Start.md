## With an existing CNN model
### eg. see [Pre-trained models](https://github.com/lauterbur/Flex-sweep/wiki/Pre-trained-models)

To classify data using the pre-trained YRI model, download the yriModel and yriNormBins, then:

`singularity exec train.sif python3 FlexSweep_classify.py <outputdir> <classifyName> (--hapmap <path.hap> <path.map> | --vcf <path.vcf>) --modelLoc yriModel --normLoc yriNormBins`

## Training your own model

then other steps
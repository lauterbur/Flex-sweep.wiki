#### Run from Flex-sweep/flex-sweep directory with singularity container at https://zenodo.org/record/7860595 as
`singularity exec flex-sweep.sif python3 /<flex-sweep command>`

## With an existing CNN model
### eg. see [Pre-trained models](https://github.com/lauterbur/Flex-sweep/wiki/Pre-trained-models)

To classify data using the pre-trained YRI model, download the yriModel from zenodo and download and unzip yriNormBins from github, then:

`singularity exec flex-sweep.sif python3 /FlexSweep_classify.py myOutputDir myData --hapmap mydata.hap mydata.map --modelLoc yriModel --normLoc yriNormBins`

## Training your own model
1. **[Simulate training data](https://github.com/lauterbur/Flex-sweep/wiki/Simulation)**

`singularity exec flex-sweep.sif python3 /FlexSweep_simulate.py myOutputDir myConfig.txt 12000 100 --numJobs 12`
Note: `--numJobs` may need to be tuned to keep from overrunning the available memory since discoal can require a lot of RAM. If it fails with an out of memory error, reduce `--numJobs` and restart with `--continue`.

2. **[Calculate statistics and create feature vectors](https://github.com/lauterbur/Flex-sweep/wiki/Create-feature-vectors)**

`singularity exec flex-sweep.sif python3 /FlexSweep_fv.py myOutputDir 100`
Note: The number of chromosomes (100) should match what was used for simulating.

3. **[Training](https://github.com/lauterbur/Flex-sweep/wiki/Training)**

`singularity exec flex-sweep.sif python3 /FlexSweep_train.py myOutputDir`
- [Plot](https://github.com/lauterbur/Flex-sweep/wiki/Plotting) your training accuracy:
`singularity exec flex-sweep.sif python3 /FlexSweep_plot.py outputDir train `

4. **[Classification](https://github.com/lauterbur/Flex-sweep/wiki/Classification)**

`singularity exec flex-sweep.sif python3 /FlexSweep_classify.py myOutputDir myData --hapmap mydata.hap mydata.map`
- [Plot](https://github.com/lauterbur/Flex-sweep/wiki/Plotting) your classification results:
`singularity exec flex-sweep.sif python3 /FlexSweep_plot.py outputDir classify --classifyName nameClassifiedData`
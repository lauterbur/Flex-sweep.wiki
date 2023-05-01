Once you have created (or downloaded) a trained model, you can use it to classify new data. This command takes the form:

`singularity exec train.sif python3 /FlexSweep_classify.py <outputdir> <classifyName> (--hapmap <path.hap> <path.map> | --vcf <path.vcf>) (--keepWindows) (--keepStats) (--continue) (--modelLoc <path>) (--normLoc <path>) (--numJobs <val>) (--threshold 0.5) (--classifyOnly test/classification/fvs)`

Arguments:
+ **outputDir**: The name of the directory with all of the Flex-sweep files. Flex-sweep will create a "classification" directory inside \<outputDir\> for the output from this step.
+ **classifyName**: The name of the data set being classified. This can be useful to distinguish multiple data sets classified using the same model (for example, scaffolds that are stored in different files, separate populations, etc.). Avoid underscores, dashes, or periods in this name.
+ **--hapmap**: The path to a hap file and its map file with the data to be classified (see [Input data formatting](https://github.com/lauterbur/Flex-sweep/wiki/Input-data-formatting)). Mutually exclusive with `--vcf`
+ **--vcf**: NOT CURRENTLY IMPLEMENTED. The path to a vcf file with the data to be classified (see [Input data formatting](https://github.com/lauterbur/Flex-sweep/wiki/Input-data-formatting)). Mutually exclusive with `--hapmap`
+ **--keepWindows**: optional. Specify to keep the hapmap files resulting from splitting the input data into sliding windows. If not set, these files will be removed once the statistics have been calculated.
+ **--keepStats**: optional. Specify to keep the statistics calculated for each sliding window. If not set, these files will be removed once the feature vectors have been created.
+ **--continue**: If not specified, Flex-sweep assumes that no windows have been created nor calculations performed and will start from scratch. It will overwrite any existing window, statistic, and feature vector files. If `--continue` is provided, Flex-sweep will first look for any missing window or statistic files and create those before creating feature vectors.
+ **--modelLoc: optional. The path to the model file to be used for classification. This file should contain "saved_model.pb," an "assets" folder, and a "variables" folder.
+ **--normLoc**: optional. The path to the directory with averages binned by allele frequency to normalize the statistics calculated for the data, if not created by a previous run of FlexSweep_fv.py. Each bin file contains a mean and standard deviation for 2% allele frequency bins for one of the 11 statistics. If providing these yourself, they should be generated from simulations using the same demographic model as the CNN model was trained with.
+ **--numJobs: optional. The number of parallel jobs to run. If not specified, will run with all cpus available (using Python multiprocessing.cpu_count()).
+ **--threshold**: optional. The probability threshold at which a window will be classified as a sweep. Default is 0.5.
+ **--classifyOnly**: optional. The path to a directory of feature vectors to classify, if not at \<outputDir\>/classification/fvs.

Output:
+ A feature vector for each sliding window, at \<outputDir\>/classification/fvs
+ A classification file that includes the name of the classified data (\<classifyName\>), and the start point, end point, predicted class, and sweep and neutral probability for each window, at \<outputDir\>/classification/\<outputDir\>_classes.txt

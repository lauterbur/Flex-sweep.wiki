Flex-sweep uses a convolutional neural network to classify neutral and sweep regions. It must be trained on feature vectors consisting of summary statistics (see [Calculating Statistics](https://github.com/lauterbur/Flex-sweep/wiki/Calculating-Statistics) calculated from simulated data (see [Simulation](https://github.com/lauterbur/Flex-sweep/wiki/Simulation)).

The training step is as follows:

`singularity exec train.sif python3 FlexSweep_train.py <outputDir> (--fvLoc <path>) (--fvSplit 10000 80) (--continue)`

Arguments:
+ **outputDir**: This is where Flex-sweep will look for everything and create its files.
+ **--fvLoc**: optional. Where you want Flex-sweep to look for the neutral_train.fv, neutral_predict.fv, sweep_train.fv, and sweep_predict.fv feature vector files. If not provided, it will look for neutral.fv and sweep.fv in \<outputDir\>/fvs (where they would have been created by a previous run of FlexSweep_fv.py) and split them according to --fvSplit.
+ **--fvSplit**: optional, default is 10000 80 (10,000 feature vectors, 80% training). How many feature vectors from each neutral.fv and sweep.fv file to use for the training and testing step and the percent of these to use for training (vs. internal testing). Additional feature vectors in each file will be used for the separate prediction step to calculate accuracy metrics - there must be at least 32 for each type (neutral and sweep), better if 100+.

Note: Flex-sweep separates out neutral.fv and sweep.fv into separate files for the training/testing step and a separate prediction step to calculate accuracy metrics. It does this by line number in each file, so if feature vectors were not created in a random order (for example, if the first 5,000 were complete sweeps, and the last 5,000 were incomplete sweeps), the training and hold-back prediction sets will be biased.

This will create a CNN model to be used for classifying (in \<outputDir\>/\<outputDir\>Model), and classifications on the held-back prediction set (in  \<outputDir\>/\<outputDir\>Model/\<outputDir\>Predictions). These predictions can be used to calculate and plot accuracy metrics (see [Plotting](https://github.com/lauterbur/Flex-sweep/wiki/Plotting))
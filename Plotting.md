Plots can be generated for the results of the training or the results of a classification run. This requires the FlexSweep_plot.py script and cannot be run through the singularity container at this time. Dependencies are python3, R, and R libraries ggplot2, tidyverse, viridis, and yardstick.

To generate a plot of the training history, ROC, and accuracy metrics, run:

python3 /mnt/FlexSweep_plot.py /<outputdir/> train

To generate a plot of sweep probabilities across a classified region, run:

python3 /mnt/FlexSweep_plot.py /<outputdir/> classify --classifyName /<nameForClassifiedData/>

Arguments:
+ **outputDir**: Provide the name of the top-level directory for your training run and/or models, should be the same as you provided to FlexSweep_train.py
+ **mode**: train (for plotting accuracy results from training) or classify (for plotting classification results)
+ **predLoc**: used with the `train` option - optional, the path to the directory containing the predictions neutral.preds and sweep.preds\nif not used, assumes predictions exist in outputDir/Model/testPredictions/'
+ **classifyName**: used with the `classify` option - a simple name to give the classified data

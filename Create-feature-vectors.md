To create the feature vectors provided to the convolutional neural network, 11 statistics are calculated for each simulation, at 21 sliding positions across the locus, and across five window sizes per position. This is a total of 1,155 statistics calculated for each simulation. Statistics and feature vectors can be created from Flex-sweep simulations, or other provided simulations.

The statistics calculation and feature vector creation step is as follows:

`singularity exec flex-sweep.sif python3 /FlexSweep_fv.py <outputDir> <numChroms> (--numJobs <>) (--continue) (--rMap) (--keepSims) (--keepStats) (--onlyFV)`

Arguments:
+ **outputDir**: This is where Flex-sweep will look for everything and create its files.
+ **numChroms**: The number of simulated chromosomes.
+ **--numJobs**: optional. The number of parallel jobs to run. If not specified, will run with all cpus available (using Python multiprocessing.cpu_count()).
+ **--continue**: optional. If not specified, Flex-sweep assumes that no calculations have been performed and will start from scratch. It will **__overwrite any existing statistic and feature vector files__**. If `--continue` is provided, Flex-sweep will first look for any missing statistic files and calculate those before creating feature vectors.
+ **--rMap**: optional. A recombination map with two tab-separated columns: position    rate(cM/bp). The position is the ending position in bp of the simulated region with the rate given in the second column.
+ **--keepSims**: optional. If specified, all simulations will be kept after feature vectors are complete. This is useful if you are troubleshooting, but we're talking about potentially thousands of files, so for a full run you'll want to get rid of these ASAP. If not specified, all simulations will be deleted when the calculation step is finished.
+ **--keepStats**: optional. If specified, all intermediate statistics files will be kept after feature vectors are complete. This is useful if you are troubleshooting, but for a full run these should be deleted ASAP. If not specified, all statistic files will be deleted when the feature vectors are complete.
+ **--onlyFV**: optional. For cases when you may have all of the statistics files ready to go and just want to compile them into feature vectors.

If you are providing your own training simulations, place them in \<outputDir\>/training_data/neutral_data and \<outputDir\>/training_data/sweep_data, named as neutral_data_*.out and sweep_data_*.out.

Output:
+ A feature vector for each input simulation, in \<outputDir\>/fvs. If the arrays of simulation parameters were available at \<outputDir\>/training_data/neutral_data/array_neutral.txt and \<outputDir\>/training_data/sweep_data/array_sweep.txt, the feature vectors will include the parameter values corresponding to the simulation for each feature vector.
++ **Note**: The feature vectors are not currently randomized with respect to the input simulations. That means that if there is some order in the input (e.g. sweep_data_1.out - sweep_data_5000.out are complete sweeps and sweep_data_5001.out - sweep_data_10000.out are incomplete) this will be reflected in the order of feature vectors, including when they are split into training and hold-back data. This has the potential to bias your training and validation if not taken into account when ordering user-provided simulations.
+ If `--keepStats`, statistics files for each simulation in \<outputDir\>/training_data/neutral_data/stats and \<outputDir\>/training_data/sweep_data/stats. Output feature vector files will be in \<outputDir\>/fvs.
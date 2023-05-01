Flex-sweep is based on a supervised machine learning method that relies on **training simulations**. This is simulated data with a known category of "neutral" or "sweep." It is these known categories that allow Flex-Sweep to determine what elements of the feature vector most reliably distinguish neutral regions from swept regions.

You can run simulations from Flex-sweep using discoal (Kern and Schrider 2016), or you can provide your own ms-formatted simulation files from any simulation program that suits your needs and has the ability to simulation selection, such as msprime (Baumdicker et al. 2022) or SLiM (Haller and Messer 2019). If you are providing your own simulations, each iteration should be in its own file, and neutral files should be in a separate directory from sweep files, with nothing else in each directory. As in ms (Hudson 2002) and discoal, files should have six header lines before the variant lines, as follows:

```
<parameters for run, or placeholder> 
<random_seed_1 random_seed_2 or placeholder>

//
segsites: <value>
positions: <space-delimited positions from 0-1>
```

Note: **Flex-sweep currently expects 1.2 Mb regions.** The version of discoal included in the Flex-sweep singularity has been modified to allow it to generate 1.2 Mb regions.

To run your simulations from Flex-sweep, provide a config file that describes the parameter values you wish to set for effective population size, per-bp mutation rate, per-bp recombination rate, strength of selection (s), time selection ends (in generations before sampling), frequency of the selected allele when selection begins, and frequency of the selected allele when selection ends. Each value can be drawn from a distribution (uniform, normal, or exponential) or given as a fixed value. The config file also accepts parameters for demographic events, as population size changes (relative to the current effective population size) and times (in generations back in time). See the config_template.txt in the code directory (Flex-sweep/flex-sweep) or the config.txt in the example directory (Flex-sweep/example). 

A separate training array file with the specified parameter for each simulation will be made for each type (training_data/neutral_data/array_neutral.txt and training_data/sweep_data/array_sweep.txt). This information will be included in the training predictions, so can be used to investigate power and false positive rates under different parameter values. 

This command takes the form:

`singularity exec flex-sweep.sif python3 /FlexSweep_simulate.py <outputDir> <config.txt> <numSims> <numChroms> (--numJobs <>) (--continue)`

Arguments:
+ **outputDir**: Provide the name of a directory in which to put all of the Flex-sweep files. Flex-sweep will make this directory in the working directory where you run the script, please do not give a full path. This is where Flex-sweep will look for everything in the subsequent steps.
+ **config.txt**: Provide the path to your configuration file.
+ **numSims**: The number of simulations of each type (neutral and sweep) to create. 10,000 is recommended and the default.
+ **numChroms**: The number of chromosomes to simulate. This will be double the number of diploid individuals.
+ **--numJobs**: optional. The number of parallel jobs to run. If not specified, will run with all cpus available (using Python multiprocessing.cpu_count()). This may not be optimal - discoal can take a large amount of RAM, especially in sweep simulations and with large population sizes. You may need to tune numJobs to fit discoal within your RAM constraints.
+ **--continue**: optional. If not specified, Flex-sweep assumes that no simulations have been created so far and **_will overwrite any existing simulations and training arrays_**. If `--continue` is provided, Flex-sweep will first look for the training arrays, then for any missing or incomplete simulation files and run only those. This searching process can take a little while, but takes less time than running everything from scratch.

Output:
+ An array of parameter values used to generate each simulation, at <outputDir>/training_data/neutral_data/array_neutral.txt and <outputDir>/training_data/sweep_data/array_sweep.txt
+ A single ms-formatted output file for each simulation, in \<outputDir\>/training_data/neutral_data and \<outputDir\>/training_data/sweep_data
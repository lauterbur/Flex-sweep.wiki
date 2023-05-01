Flex-sweep is run with a singularity container, found at [<dryad link>](https://zenodo.org/record/7313705#.Y3LQr77ML0p).

Download the singularity container (flex-sweep.sif) to your local server or HPC, and run as:
singularity exec flex-sweep.sif /<your FlexSweep command line>
or
apptainer exec flex-sweep.sif /<your FlexSweep command line>

The FlexSweep scripts exist within the singularity container.
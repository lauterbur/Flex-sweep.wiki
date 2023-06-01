Flex-sweep is run with a singularity container at https://zenodo.org/record/7860595.

Download the singularity container (flex-sweep.sif) to your local server or HPC, and run as:
singularity exec flex-sweep.sif /<your FlexSweep command line>
or
apptainer exec flex-sweep.sif /<your FlexSweep command line>

The FlexSweep scripts exist within the singularity container, so there is no need to download this repository. Copying the example configuration file as a template is recommended.
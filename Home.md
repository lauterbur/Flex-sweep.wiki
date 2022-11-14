# Welcome to the Flex-sweep wiki!

+ [Installation](https://github.com/lauterbur/Flex-sweep/wiki/Installation-and-requirements)
+ [Quick Start](https://github.com/lauterbur/Flex-sweep/wiki/Quick-Start)
+ [Simulation](https://github.com/lauterbur/Flex-sweep/wiki/Simulation)
+ [Calculating statistics and creating feature vectors](https://github.com/lauterbur/Flex-sweep/wiki/Create-feature-vectors)
+ [Training](https://github.com/lauterbur/Flex-sweep/wiki/Training)
+ [Classifying](https://github.com/lauterbur/Flex-sweep/wiki/Classification)
+ [Plotting](https://github.com/lauterbur/Flex-sweep/wiki/Plotting)

- Note that Flex-sweep currently assumes diploid individuals.

#### Run from Flex-sweep/flex-sweep directory with singularity container at https://zenodo.org/record/7313705#.Y3LQr77ML0p as
`singularity exec flex-sweep python3 <flex-sweep command>`

### Flex-sweep creates an important directory structure within the output directory you specify. It is important that files created by Flex-sweep stay in these locations for subsequent steps. You can provide your own data, please see the appropriate section above for how to do so.
```
outputDir
      |
      -- training_data
              |
              -- neutral (includes a file for each simulation)
                      |
                      -- stats
                              |
                              -- bins (normalization)
                              -- ...
              -- sweep (includes a file for each simulation)
                      |
                      -- stats
                               |
                              -- ...
      -- fvs (training feature vectors)
      -- model (includes model files, history, model test predictions)
              |
              -- model directory
                    -- predictions
                    -- model files
      -- classification
            -- data_windows (includes a separate file and subdirectory for each window, and a fv for each window)
                    |
                    -- window_subdirectories
                            |
                            -- stats
                                    |
                                    -- ...
            -- fvs (from sliding windows)
      -- classes.txt (classification output)
      -- plots
```
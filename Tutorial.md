## Building your first workflow.

This tutorial will guide you through how to prepare a workflow that will take in downloaded CMIP5 data and output plots of the Niño 3.4 index.

This tutorial assumes that you have connected to the CWSLab virtual machine and performed the first three steps in the [[Getting Started|Getting Started]] section.

### Where does the system write out files?

You can use this system to write out results to any area that you have access to on the /g/data1 file system. However, for this tutorial we will use the default data paths for certain types of files, based on the CMIP5 data reference syntax. These default patterns all write files out to the `/short/$PROJECT/$USER/tmp` directory, with sub-directories for authoritative files and staging areas named according to users’ projects and username. 

### Step 1: Add the Input Dataset.

The first step is to set up the input dataset. For this case, we are 
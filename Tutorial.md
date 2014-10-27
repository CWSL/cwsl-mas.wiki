## Building your first workflow.

This tutorial will guide you through how to prepare a workflow that will take in downloaded CMIP5 data and output plots of the Niño 3.4 index. The tutorial workflow uses processing scripts from the collection that can be accessed at the [CWSLab climate tools repository](https://github.com/CWSL/cwsl-ctools).

This tutorial assumes that you have connected to the CWSLab virtual machine and performed the first three steps in the [[Getting Started|Getting Started]] section.

### Where does the system write out files?

You can use this system to write out results to any area that you have access to on the `/g/data1/` file system at NCI. However, for this tutorial we will use the default data paths for certain types of files based on the CMIP5 data reference syntax. These default patterns all write files out to the `/short/$PROJECT/$USER/tmp` directory.

### Step 1: Add the Input Dataset.

The first step is to set up the input dataset. For this case, we are starting with CMIP5 data from the NCI downloaded archive. In the module select area, select the `CMIP5` module and drag it onto the workspace. To easily select the module, type its name into the module select box. This module represents the entire collection of downloaded CMIP5 data at NCI.

![Selecting the CMIP5 module](https://github.com/CWSL/cwsl-mas/blob/master/img/select_cmip5.png)

As the workflow stands, this dataset will include the entire CMIP5 archive! We now need to add constraints to restrict the number of files down to a more reasonable level. Do this using the `Constraint Builder` module. This module adds restrictions to a dataset.

Like before, select it from the Modules panel and drag it to the work space. Connect its output to the input of the `CMIP5` module. To add constraints, you will need to type into the `constraint_string` box with the `Constraint Builder` selected. For a first example, we will restrict our Dataset to monthly 'tos'
 (temperature at ocean surface) data from the 'inmcm4' model, experiments 'rcp45' and 'rcp85'. These constraints can be added by typing the following string into the `constraint_string` box:
`experiment = rcp85, rcp45 ; variable = tos ; model = inmcm4 ; frequency = mon`

![Setting the constraint_string](https://github.com/CWSL/cwsl-mas/blob/master/img/constraint_string.png)

The name of the attribute you want to constrain is followed by an equal sign then a list of values that the constraint can take, separated by commas. Different constraints are separated by a semicolon. If you do not want to restrict the values that a constraint can take then leave it out of the string completely.

###Step 2: Create Python Catalogue Files

We have now created our input Dataset. Downloaded CMIP5 data is usually split into separate files for different time slices. The next step in our example workflow is to join these individual downloaded netCDF files into a single catalogue for each 'model run'. For example, the MIROC5, rcp45 daily tos data for ensemble member r2i1p1 is made up of a number of netCDF files, one per ten-year block:

* `tos_day_MIROC5_rcp45_r2i1p1_20060101-20091231.nc`
* `tos_day_MIROC5_rcp45_r2i1p1_20100101-20191231.nc`
* `tos_day_MIROC5_rcp45_r2i1p1_20200101-20291231.nc`
* `tos_day_MIROC5_rcp45_r2i1p1_20300101-20391231.nc`
* `tos_day_MIROC5_rcp45_r2i1p1_20400101-20491231.nc`
* `tos_day_MIROC5_rcp45_r2i1p1_20500101-20591231.nc`
* `tos_day_MIROC5_rcp45_r2i1p1_20600101-20691231.nc`
* `tos_day_MIROC5_rcp45_r2i1p1_20700101-20791231.nc`
* `tos_day_MIROC5_rcp45_r2i1p1_20800101-20891231.nc`
* `tos_day_MIROC5_rcp45_r2i1p1_20900101-20991231.nc`
* `tos_day_MIROC5_rcp45_r2i1p1_21000101-21001231.nc`

To use these in modules further along in the workflow, it is helpful to be able to address these files as a single file for the entire run. In this workflow we use a module called 'CDScan', which uses the Python CDAT library to create a single-file catalogue of these files.

Add the 'CDScan' module to your workflow and connect it to the output of the 'PatternDS'. ‘CDScan’ has two input ports that we need to address. The first is 'execution_mode'. There are three options in the drop-down box for this option - 'local', 'testing' and 'simulate'. The 'testing' option is used for development testing, 'local' runs the process on the local virtual machine and 'simulate' prints the commands that would be run to the terminal, but does not actually execute them.

The other important input port in the 'CDScan' module is the 'output_pattern'. The importance of output_patterns will be covered later in the tutorial, but for now make sure that the value is set to the string 'default'. This will write the output of this process to a local temporary directory.

Now set the execution mode of CDScan to 'simulate' and click the VisTrails 'execute' button. Look at the terminal window to ensure that the commands to be executed look correct. Now change the execution mode to 'local' and run the workflow again. You have created your first files with the Model Analysis Service. 
Here are the features that we're working on developing. It's an open source project, so feel free to fork our GitHub repos and contribute!

1. Handling of modules that take more than one input files
  * [This issue](https://github.com/CWSL/cwsl-mas/issues/14) discusses the mapping of conflicting constraints
  * [This issue](https://github.com/CWSL/cwsl-mas/issues/31) discusses the handling of metadata

2. Better handling of file name patterns to avoid proliferation
  * See [this issue](https://github.com/CWSL/cwsl-mas/issues/21) for details

3. Hide the wrapper process from the user
  * See [this issue](https://github.com/CWSL/cwsl-mas/issues/8)
  * Eventually we may simply have a graphical user interface where the user just enters a few details relating to their command line program and the wrapper is automatically generated. Such functionality already exists in generic VisTrails, we just had to edit the source code for our purposes.
  * Another option may be to create wrappers automatically from JSON files - i.e. a user specifies the inputs, outputs, any added constraints and the command line program to run.

4. Use [THREDDS](http://www.unidata.ucar.edu/software/thredds/current/tds/) for data access instead of depending on cdscan
  * Since cdscan is a CDAT function, the merging of different files can only be done with Python at the moment

5. Make it easier for people to use the plugin on their own machine and with their own data 
  * At the moment the documentation mainly caters for people who are analysing CMIP data on the NCI machines 
  * As well as improving the documentation, we need to make it easier for people to describe their own filename patterns / filesystem   

5. Use the UV-CDAT version of VisTrails
  * They've taken the generic VisTrails and built it into UV-CDAT

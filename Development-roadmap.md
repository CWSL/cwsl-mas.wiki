Here are the features that we're working on developing. It's an open source project, so feel free to fork our GitHub repos and contribute!

1. Handling multiple collections of input files when two or more of those collections have conflicting attributes
  * See [this pull request](https://github.com/CWSL/cwsl-mas/pull/23) for details

2. Better handling of file name patterns to avoid proliferation
  * See [this issue](https://github.com/CWSL/cwsl-mas/issues/21) for details

3. Hide the wrapper process from the user
  * See [this issue](https://github.com/CWSL/cwsl-mas/issues/8)
  * Eventually we may simply have a graphical user interface where the user just enters a few details relating to their command line program and the wrapper is automatically generated. Such functionality already exists in generic VisTrails, we just had to edit the source code for our purposes.
  * Another option may be to create wrappers automatically from JSON files - i.e. a user specifies the inputs, outputs, any added constraints and the command line program to run.

4. Use [THREDDS](http://www.unidata.ucar.edu/software/thredds/current/tds/) for data access instead of depending on cdscan
  * Since cdscan is a CDAT function, the merging of different files can only be done with Python at this stage

5. Use the UV-CDAT version of VisTrails
  * They've taken the generic VisTrails and built it into UV-CDAT


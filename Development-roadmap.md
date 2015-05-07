Here are the features that we're working on developing. It's an open source project, so feel free to fork our GitHub repos and contribute!

1. Handling multiple collections of input files when two or more of those collections have conflicting attributes (Status: CRITICAL)
  * See [this pull request](https://github.com/CWSL/cwsl-mas/pull/23) for details

2. Have more of the wrapper information hidden from the user (Status: ENHANCEMENT)
  * See [this issue](https://github.com/CWSL/cwsl-mas/issues/8)
  * Eventually we may simply have a graphical user interface where the user just enters a few details relating to their command line program and the wrapper is automatically generated. Such functionality already exists in generic VisTrails, we just had to edit the source code for our purposes.
  * Another option may be to create wrappers automatically from JSON files - i.e. a user specifies the inputs, outputs, any added constraints and the command line program to run.

3. Better handling of file name patterns to avoid proliferation (Status: ENHANCEMENT)
  * See [this issue](https://github.com/CWSL/cwsl-mas/issues/21) for details

4. Use the UV-CDAT version of VisTrails (Status: ENHANCEMENT) 
  * They've taken the generic VisTrails and built it into UV-CDAT

5. Use OpenDAP for data access instead of depending on cdscan (Status: ENHANCEMENT)
  * Since cdscan is a CDAT function, the merging of different files can only be done with Python at this stage

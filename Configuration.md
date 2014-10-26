# Configuration Options

Configuration options of the cwsl vistrails plugin can be found from the Vistrails Menu under Packages->Climate and Weather Science Laboratory -> Configure

**drs_basepath** Path to CMIP style data that conforms to the [Data Reference Syntax and Controlled Vocabularies](http://cmip-pcmdi.llnl.gov/cmip5/docs/cmip5_data_reference_syntax.pdf) 

**authoritative_basepath** Path to currated data shared by participants in the CWSLab

**user_basepath** Path to store files produced by this package, default='/short/ _PROJECT_ / _USER_ /'

**execution_options** 
    * force - Overwite existing files
    * update - Only create new files
    * update_if_newer - Create new files and files where input is newer than the output

**simulate_execution** (True/False) Display commands that would be run in debug window upon execution of a workflow.

**debug** (True/False) Show extra debugging information

**cwsl_ctools_path** Path to scripts required by the cwsl-mas vistrails plugin (Git repo https://github.com/CWSL/cwsl-ctools) 

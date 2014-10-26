# Installation

Users of the NCI cloud computing environment (CWSLab Desktop) can start using the cwsl-mas plugin by using a pre-installed version of the cwsl-mas vistrails plugin (see for the impatient). However it is recommended that you create your own copy of this repository which we hope will encourage better software development practices in the Australian Climate Community, and allow sharing and collaboration of climate analysis scripts, software and workflows (see from source).

###For the impatient

1. Setup vistrails user package directory

        mkdir ${HOME}/.vistrails/userpackages

2. Set an environment variable to tell vistrails where to find user packages

        echo VISTRAILS_USER_PACKAGES=${HOME}/.vistrails/userpackages >> ${HOME}/.bashrc

3. Add cwsl-mas plugin 

        ln -s /g/data/r87/public/apps/cwsl-mas/master/cwsl {HOME}/.vistrails/userpackages`

4. Launch Vistrails from the Applications menu or run the command 'vistrails' from the shell.

### From source (recommended)

1. First go to https://github.com/ and register
2. Then go the CWSL repository: https://github.com/CWSL/cwsl-mas
3. On the top right hand side, click on the 'Fork' button: https://github.com/CWSL/cwsl-mas/fork
4. On your local machine, create a directory where you will keep a copy of the repository

        mkdir ${HOME}\src

5. Checkout the repository to this directory with git clone:

        git clone https://<username>@github.com/<username>/cwsl-mas.git {HOME}\src\cwsl-mas

6. Repeat this process for the repositories https://github.com/CWSL/cwsl-ctools and 
https://github.com/CWSL/cwsl-workflows
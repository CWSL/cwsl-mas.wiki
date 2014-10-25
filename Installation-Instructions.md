# Installation Instructions

Users of the NCI cloud computing environment (CWSLab Desktop) can start using the cwsl-mas plugin by using a pre-installed version of the cwsl-mas vistrails plugin (see for the impatient). However it is recommended that you create your own copy of this repository which we hope will encourage better software development practices in the climate community and allow sharing and collaboration of climate analysis scripts, software and workflows (see installing your own copy).

###For the impatient

Setup vistrails user package directory

`mkdir ${HOME}/.vistrails/userpackages`

Set an environment variable to tell vistrails where to find user packages

`echo VISTRAILS_USER_PACKAGES=${HOME}/.vistrails/userpackages >> ${HOME}/.bashrc`

Add cwsl-mas plugin 

`ln -s /g/data/r87/public/apps/cwsl-mas/master/cwsl {HOME}/.vistrails/userpackages`

Launch Vistrails

### From source (recommended)
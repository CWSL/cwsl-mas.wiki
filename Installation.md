# Installation

Users of the NCI cloud computing environment (CWSLab Desktop) can start using the cwsl-mas plugin by using a pre-installed version of the cwsl-mas vistrails plugin (see for the impatient). However it is recommended that you create your own copy of this repository (see from source) which we hope will encourage better software development practices, and allow sharing and collaboration of climate analysis scripts, software and workflows.

###For the impatient

1. Connect to the CWSLab Desktop and open a terminal window (shell command prompt). Setup a vistrails user package directory

        mkdir ${HOME}/.vistrails/userpackages

2. Add a environment variable to tell vistrails where to find user packages. Note this will require you to logout and log back in to take effect.

        echo VISTRAILS_USER_PACKAGES=${HOME}/.vistrails/userpackages >> ${HOME}/.bashrc

3. Add the cwsl-mas plugin to your user packages directory. 

        ln -s /g/data/r87/public/apps/cwsl-mas/master/cwsl {HOME}/.vistrails/userpackages`

4. Launch Vistrails from the Applications menu or run the command 'vistrails' from the shell.

5. Enable the cwsl package. Select Edit->Preferences from the Vistrails menu. Select the Module Packages and enable the cwsl package.

### From source (recommended)

1. First go to https://github.com/ and register
2. Create a 'Fork' of each repository by selecting each repository ([cwsl-mas](https://github.com/CWSL/cwsl-mas), [cwsl-ctools](https://github.com/CWSL/cwsl-ctools), and [cwsl-workflows](https://github.com/CWSL/cwsl-workflows)) and then the 'Fork' button on the top right hand side, or simply follow the links below: 
  * https://github.com/CWSL/cwsl-mas/fork 
  * https://github.com/CWSL/cwsl-ctools/fork
  * https://github.com/CWSL/cwsl-workflows/fork

4. Connect to the CWSLab Desktop and create a directory where you will keep a copy of the repositories

        mkdir -p ${HOME}/src/cwsl-mas
        mkdir -p ${HOME}/src/cwsl-ctools
        mkdir -p ${HOME}/src/cwsl-workflows

5. Checkout the repository to this directory with git clone, (replace <username> with your registered git username):

        git clone https://<username>@github.com/<username>/cwsl-mas.git ${HOME}/src/cwsl-mas
        git clone https://<username>@github.com/<username>/cwsl-ctools.git ${HOME}/src/wsl-ctools
        git clone https://<username>@github.com/<username>/cwsl-workflows.git ${HOME}/src/cwsl-workflows

6. Setup a vistrails user package directory

        mkdir ${HOME}/.vistrails/userpackages

7. Add the cwsl-mas plugin to your user packages directory. 

        ln -s ${HOME}/src/cwsl-mas/cwsl {HOME}/.vistrails/userpackages`

8. Add a environment variable to tell vistrails where to find user packages. Note this will require you to logout and log back in to take effect.

        echo VISTRAILS_USER_PACKAGES=${HOME}/.vistrails/userpackages >> ${HOME}/.bashrc

9. Launch Vistrails from the Applications menu or run the command 'vistrails' from the shell. 

10. Enable the cwsl package. Select Edit->Preferences from the Vistrails menu. Select the Module Packages and enable the cwsl package.

11. Configure the cwsl package. 
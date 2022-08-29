# Downloading and installing aa

There are two ways to install aa. If you have git installed on your local machine, simply clone the aa repository:

	$ git clone https://github.com/automaticanalysis/automaticanalysis

If you do not have git installed, visit https://github.com/automaticanalysis/automaticanalysis and use the green (as of this writing) button to access a pull down menu that will allow you to download the code as a zip file. Unzip the file and put it somewhere convenient on your machine.

### Other required software

Basic analysis using aa only requires [MATLAB](https://uk.mathworks.com/products/matlab.html?s_tid=FX_PR_info), the [Image Processing](https://uk.mathworks.com/products/image.html?s_tid=FX_PR_info), the [Parallel Computing](https://uk.mathworks.com/products/parallel-computing.html?s_tid=FX_PR_info) and the [Statistics and Machine Learning](https://uk.mathworks.com/products/statistics.html?s_tid=FX_PR_info) toolboxes, and [SPM](http://www.fil.ion.ucl.ac.uk/spm/software).

Some types of aa analysis requires other packages such as FSL, Freesurfer, or a third-party SPM toolbox such as CONN or WDS. You will need to install these packages separately to use this functionality.

_Matlab paths_

Once you have downloaded aa and SPM, add their respective top level directories to your Matlab path. The easiest way to do this is to use the Set Path dialog box. Click Set Path on the Home tab in the Environment section. You then click "Add Folder" and select the top-level aa and SPM folders. Alternatively, you can use the addpath command in Matlab -- for instructions, type "help addpath" into the Matlab command prompt.

Type `SPM` at the Matlab command prompt to check if SPM is properly installed. The command should bring up the main SPM window. Exit, and then type `aa_ver5` at the Matlab command prompt (or whatever version of aa you are using). You should see a welcome message and a notification aa has added a few required directories to your Matlab path. You are good to go.

If Matlab cannot find SPM or aa, check that your Matlab path was modified and saved correctly.

For a guided first experience using aa, see the [Tutorial](https://github.com/automaticanalysis/automaticanalysis/wiki/Tutorial) listed in the sidebar.

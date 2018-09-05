Once the connectivity matrices have been created for each subject, you can run your PLS analysis using the mainPLS.m script.

First open matlab and cd to the directory where you want to save the output files. Copy the mainPLS.m from <path/to/scripts/> to your folder. To run the mainPLS.m script type the following in the matlab terminal

`addpath(genpath('<path/to/scripts>')) % This adds the folder containing the scripts to Matlab's path.`

`mainPLS % To run the mainPLS script`

**NOTE:** Before running mainPLS.m make sure the following variables are properly set. Open the mainPLS.m script in Matlab's editor and check if the values of each of the following variables are properly assigned.

* subjectList - Cell array with your groups
*  Make sure to also create separate cell lists containing subject ids in the groups
*   Example:

     `groupYAlist ={102,103}`

     `groupMAlist={301,302}`

     `subjectList = {groupYAlist, groupMAlist}`

* conditions - Cell array containing list of conditions
* nRoi - number of ROIs
* behav_vector and contrast_vector - Path to your behaviour vector and contrast vector. Un-comment these two when you want to run a BPLS or Non-rotated PLS
* matDirName - folder containing each subjects connectivity matrices.

More variables for the PLS analysis...
* option.method - Value between 1 to 6 depending on which PLS method you use.
      1 - Mean-Centering Task PLS
      2 - Non-Rotated Task PLS
      3 - Regular Behavior PLS
      4 - Regular Multiblock PLS
      5 - Non-Rotated Behavior PLS
      6 - Non-Rotated Multiblock PLS
* option.num_boot - Number of bootstraps
* option num_perm - Number of permutations
* option.stacked_behavdata - Un-comment this variable for BPLS
* option.stacked_designdata - Un-comment this variable fon Non-Rotated PLS
* outFileName - output file name for your result.mat file.
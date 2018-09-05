To create the connectivity matrices use the script **extractTimeSeriesAllROI.m** in the scripts folder.

**Name:** extractTimeSeriesAllROI(subject_id,dirPath, dirPrefix, roiPath, checkRes )

**Description:** This function computes the connectivity matrix for each subject and saves the output in the subject's Nifti/Connectivity/dirPrefix folder. 

The saved output file is called subjXXX_Condition.mat (eg: subj102_EncSpatEasy.mat). It contains two variables:

* R - NxN connectivity matrix containing Pearson correlation coefficients between each of the N ROIs
* outMat - blocked time series containing the concatenated time series for each task condition

**Inputs:**

* subject_id - subjectID or subject directory name
* dirPath - folder to save the output MAT files (containing the connectivity mat, R, and the concatenated time series, outMat)
* dirPrefix - name of directory where the output files are saved.
* roiPath - path to folder containg ROI mat files.
* checkRes - Optional input. 1 - Extract residuals. 0 - Extract task signal (default: 1)
Example usage:

`extractTimeSeriesAllROI('s102', '/path/to/subject/folder', 'myConnectivityMats','/path/to/roi_files')`
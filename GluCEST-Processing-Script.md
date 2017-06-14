# Motivation: 

This wiki details the processing script for the GluCEST data. The script is located: /import/monstrum/ONM/scripts/7T/glucest_script.sh

Subject 7T data is located in /import/monstrum/ONM/7T/subjects/bblid_scanid
Subject 3T data is located in /import/monsturm/ONM/subjects/bblid_scanid


The following steps relate to 7T data processing but will need some 3T data to register ROIs
All processed data from this script will end up in folders inside the individual subject's folder
There are two sets of data collected during the scan: Axial slices (labeled EP, used for entorhinal and temporal pole ROIs) and sagittal slice (labeled mOFC, used only for mOFC ROI)

Locating and preparing data needed to extract initial entorhinal, temporal pole, and mOFC ROIs

1. Create a file name with bblid_scanid of all the subjects that need to be processed
 * The script then creates a variable for just bblid to be used to retrieve 3T data later on in the script, since the scanid for 3T and 7T are different
2. Folders are created in the 7T directory for the subject to hold output files
3. Next, the pathway to CEST dicoms are located for the subject for both EP and mOFC
 * Because there are two sets of data that have folders labeled similarly - with *None_prepflash* and varying series numbers, a step was created to select the first None_prepfalsh with data as the EP and second as mOFC since data was always collected in that order
4. The actual dicom files are then located and renamed to be used to extract ROI slices
5. Dicoms2nifti is run on the dicom files; where the output is the cest nifti and the input is the dest dicoms. The first step listed is for the EP slice and the second is for mOFC. Because of the orientation, an additional flag is needed for the EP slice. 

    dicom2nifti.sh -uF -r Y [OUTPUT] [INPUT]
    dicom2nifti.sh -u -r Y [OUTPUT] [INPUT] 

Extracting entorhinal, temporal pole, mOFC ROIs and axial and sagittal structural slices. 

1. extract_slice.sh is run for entorhinal, temporal pole, mOFC

    extract_slice -MultiLabel [ROI INPUT] [CEST NIFTI] [OUTPUT EXTRACTED ROI] 
    extract_slice.sh -MultiLabel [MPRAGE INPUT] [CEST NIFTI] [OUTPUT EXTRACTED STRUCTURAL SLICE] 

2. FSLSTATS to find mean, standard deviation, vowels, volume of the extracted ROIs
    
     fslstats [CEST NIFTI] -k [CEST ROI] -M -S -V

Thresholding of B0MAP for EP and mOFC slices under 2 conditions 
1. B0MAPs are found the same way as the CEST dicoms in order to correctly match the EP and mOFC with the correct slice collected
2. Dicoms2nifti is then run 

    dicom2nifti.sh -uF -r Y [OUTPUT EP nifti] [INPUT EP dicoms]
    dicom2nifti.sh -u -r Y [OUTPUT mOFC nifti] [INPUT mOFC dicoms]

3. Both B0MAPs get thresholded under 2 conditions (-1 to 1 and -.3 to .3) and then binarized; this is done in 3 steps
    fslmaths [INPUT original nifti] -thr -1 -utrh 1 [OUTPUT threshold nifti]
    fslmaths [INPUT threshold nifti from above] -add 1.01 [OUTPUT temp nifti]
    fslmaths [INPUT temp nifti] -bin [OUTPUT binarized nifti]

In the first step, -1 and 1 change to -.3 and .3 for the second condition

4. Stats were then run for volume for both thresholded versions

Thresholding of B1MAPs for EP and mOFC under 2 conditions
1. This is done in the same way as above for the B0MAP, but the thresholds are 0.3-1.3 and 0.5-1.3
2. Stats are also calculated for volume

A binary ROI mask for entorhinal, temporal pole, and mOFC was created for quantification and to measure its size 

### Extracting all right hemisphere and left hemisphere ROIs

Unlike the entorhinal, temporal pole, and mOFC ROIs from previous steps, ROIs located in the subjects folder under 7T_ROIs/all_fs_ROIs will not have been created via inscribe and are therefore not registered from 3T data, so this will be the first step 

 * Register 3T to 7T space
    antsRegistrationSyNQuick.sh -d 3 -f [INPUT 7T MPRAGE] -m [INPUT 3T bet corrected MPRAGE] -o [OUTPUT bblid_Reg3T_2_7T]
 * Register 3T ROIs to 3T_2_7T space
    antsApplyTransforms -d 3 -n MultiLabel -i [INPUT all_fs_ROI] -o [OUTPUT registered ROI] -r [INPUT 7T MPRAGE] -t [INPUT 3T_2_7T0GenericAffine.mat]
 * Once the registered ROIs were created, they could be extracted from the CEST map in the same way as the original ROIs, using extract_slice.sh 
     
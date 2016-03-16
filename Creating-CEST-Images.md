This first step is done through Matlab and will be completed before running the script to extract individual ROIs from the CEST images. 

# Some background info

The data collected on the 7T is collected in two slices - one in the sagittal and one in the axial direction. The sagittal slice is used to initially process the mOFC ROI and the axial slice is initially used to process the EP ROIs (entorhinal and temporal pole). Therefore, the following steps will be done twice: once for the sagittal slice and once for the axial slice. 

# Getting Started

Once Matlab has been opened, there are several paths that will need to be added before processing the data. The following four paths will be added by typing addpath into the Matlab command line followed by the path to the directory that needs to be added. 

    addpath('/import/monstrum/Application/spm8/')
    addpath('/import/monstrum/Applications/matlab/')
    addpath('/import/monstrum/Applications/matlab/Matlab-Programs-with-mask/')
    addpath('/import/monstrum/Applications/matlab/matlab75_64/toolbox/mathworks')

If you try to begin processing without adding these paths, you will receive errors starting on the first step. 

To begin processing, type **cest2d_olf** into the command window. The following GUI will pop up: 

![Step one]
(https://raw.githubusercontent.com/PennBBL/7T-GluCEST/master/cest_2d_1.png)


The processing steps will proceed in the order of the numbers on the buttons in the GUI.

# Step One
1. Load REF Images
Load the folder named None_prepflash for the correct scan (EP or mOFC) by going into the folder and selecting the dicoms folder but not going into the dicoms folder. An image of the scan will pop up - close this window. 

# Step Two

2. Choose ROIs
After clicking on this second button, the next window will pop up

![Step Two]
(https://raw.githubusercontent.com/PennBBL/7T-GluCEST/master/cest_2d_2.png)

Select the freehand option all the way at the bottom. In the Matlab command window, it will ask for the number of processing ROIs needed; type in 1 and hit enter. This will then bring up the image of the brain to select the ROI that you need. In this case, outline the entire image (including skull) as wide as possible. Double click inside the circle you have drawn. This will bring up another window: 

![Step Two]
(https://raw.githubusercontent.com/PennBBL/7T-GluCEST/master/cest_2d_3.png)

There are two options, Done and Redraw. If you are happy with the outline you have drawn, click Done. If you would like to redraw the outline, click Redraw. 

You then need to select the type of mask required. A box will pop up and select niftimask. 

![Step Two]
(https://raw.githubusercontent.com/PennBBL/7T-GluCEST/master/cest_2d_4.png)

In the Matlab window, it will ask for the number of display ROIs needed. For both the EP and mOFC slices, type 0 and hit enter. 

#Step Three
3. Load WASSR - Skip this step

#Step Four
4. Load B0-GRE

The next step is to load the two B0 files in the order that they appear and that are associated with the slice you are working on (axial or sagittal). This box will pop up and you will select GRE_FIELDMAPPING. 

![Step Four]
(https://raw.githubusercontent.com/PennBBL/7T-GluCEST/master/cest_2d_5.png)

After you have loaded the two images, the next box will pop up: 

![Step Four]
(https://raw.githubusercontent.com/PennBBL/7T-GluCEST/master/cest_2d_6.png)

Click OK and then you select a phase reference point that is as black as possible close to where the ROIs you would be loading would appear (close to mOFC for the sagittal slice and close to entorhinal/temporal pole for axial slice). 

# Step Five
5. Load B1 GRE

This step has two input files, 30 degree flip and 60 degree flip. You will first load the 30 degree flip image and then the 60 degree flip image. 

# Step Six

6. Load & Calc B0 Cest

Select MTR. You will then load the 20ppm image and then the 100ppm image. This step will then have you load the 1.5-4.5 cest image associated with the correct orientation. 

#Step Seven 
7. Calc B1 Corr Cest
Just press this button - no need to load anything. 

#Step Eight
8. Display CESTOVERLAY - skip this step

#Step Nine
9. ROI CEST results
Click on this button. Then change the B0 Threshold to 0.100 and press the step 9 button again. 

You're all done! This will create the necessary CEST images for the ROI extraction step. The folders and corresponding images will appear in the None_prepflash folder you were working in. 
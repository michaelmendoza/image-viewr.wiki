Features - Currently Implemented:

Image-Viewer supports:
* overlaying multiple images on an image
* view images with a variety of selectable parameters including opacity, colormap, constrast
* image contrast selection
* creation of custom ROIs

ROI Tools:
* ROIs can be generated on top of images for manual segmentation
* Can calculate a variety of quantities including mean, standard deviation, area, number of pixels, etc
* Supports thresholding

Segmentation:
* AI assisted segmentation using deep learning techniques:
* Ability to edit/modify/stratify created segmentations
* Can import/export segmented images
* Interpolation of segmentations between slices

Post-Processing supports: (Work in Process)
* Time series analysis for the generation of T2 maps
    * Useful for DESS, Spin Echo sequences
* Multiple-Acquistion SSFP Anwyslis
* Fat Suppression Algorithms

Custom Processing Tool: (Work in process)
* Support the use of python code for image analysis 
* Based on a computation graph
* Visual method for generating new code for image analysis 
* Faster prototyping of post processing MRI algorithms

Future Features:
* Online data for training of machine learning algorithms for segmentation and image analysis
* Cloud-based storage for image data and the results of image analysis for easy sharing of analysis results with collaborators across the globe 
* Visualization for multiple things based on DiCOM data
* Image Reconstruction
  * Support reading Siemens RAW MRI data
  * Basic image reconstruction from RAW data
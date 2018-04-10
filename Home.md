Welcome to the image-viewr wiki!

The image-viewr is an open-source analysis platform for medical imaging. This platform consists of a comprehensive library tools for the analysis of musculoskeletal (MSK) imaging. This project is a web-based platform that doesn't require any software installation other than having access to a web browser like Chrome. This platform is designed to be simple and friendly for research groups to use and collaborate on image analysis projects in MRI. 

The main components of this platform are a 2D and 3D image viewer for medical images (DICOM, png, jpeg), a set of tools for image segmentation, a set of tools for generating regions of interest (ROI) on an image for data analysis, and suite of post-processing algorithms for combining multiple MRI images for data analysis. In addition, the platform supports the development of custom post-processing modules using a software tool similar to LabView for generating new post-processing algorithms.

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
* AI assisted segmentation using deep learning techniques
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
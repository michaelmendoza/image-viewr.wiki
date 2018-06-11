
# Features to be Implemented
* [ROI Features](#roi)
* [Segmentation Features](#segmentation)
* [Viewer Features](#viewer)
* [Post-Processing Features](#post-processing)
* [Custom Processing Features](#custom)
* [Testing](#testing)
* [Misc](#misc)

## ROI Features
Version 0.1:
Main Features
* [ ] Segmentation based on multiple resolutions i.e. native, 2x, 4x, etc
* [ ] Show segmentation pixels based on resolution i.e. Grid view
* [ ] Update segmentation by individuals pixels
* [ ] Bezier Curves
* [ ] Laso Tool

Updates to Features:
* [ ] ROI: Click line to split line and add point for custom ROI
* [ ] ROI: Text box for ROI parameters that you can edit inline
* [ ] ROI: Hover on ROI and highlight ROI information in list
* [ ] ROI: Create a way to add to ROI on top other ROIs
* [ ] ROI: For curves, dropdown to show point list and ability to manual change points
* [ ] ROI: (Circle ROI) Visually distinguish between hover on handle or on ROI
* [ ] ROI: (Custom ROI) Visually distinguish between hover on point, line or on ROI
* [ ] ROI: Select layer for ROI to use, don’t just use the active layer
* [ ] ROI: Show statistical information and histograms of ROI

Version: 0.2 +
* [ ] Add/Erase ROI/segmentation pixels
* [ ] ROI: Draw line through Segmentations to divide up ROIs
* [ ] ROI: Divide up segmentation into layers along an axis
* [ ] 3D ROI: Volume ROI
* [ ] 3D ROI: Surface ROI
* [ ] ROI: Repulsor/Eraser tool for updating ROIs

## Segmentation Features
Version 0.1:
Main Features:
* [ ] Interpolation of segmentations between slices
* [ ] Machine learning segmentation

Minor Features:
* [ ] Copy segmentation - For side by side
* [ ] Save segmentations - As tiff file
* [ ] Add the ability to output a TIFF for segmentations
* [ ] Ability to read in TIFF of segmentation (Supporting black-white color map)

## Viewer Features

### File Management
* [ ] File viewer - Read file - Description
* [ ] File Browser: Show sequence description and number of file
* [ ] Read in Mat Files
* [ ] Load RAW Data: GE/Siemens in python
* [ ] File Browser: Improvements
* [ ] File Browser: Hover on file and show filename/etc.
* [ ] File Browser: Delete File
* [ ] File Browser: Add a file button
* [ ] Ability to read compressed DICOMs
* [ ] Add File Load Indicator - Progress Bar
* [ ] Save DICOM data
* [ ] File Browser: Batch Processing: Handle an array of DICOM data for data processing
* [ ] File Browser: Show Name under Image (Default is filename, but you can edit it)
* [ ] Save: Save ROI, Load ROI
* [ ] Save/Load: Should be data saved in database associated with user account
* [ ] Import files/folder button
* [ ] Listener - Watch for files in a folder, load new files as they are added to folder
* [ ] Ability to organize data by patients
* [ ] Table/List view of patient/data

### DICOM
* [ ] Ability to change and save the dicom headers
* [ ] DICOM data remover 
* [ ] Using file infromation tab -> edit dicom information, then can save/copy dicom header

### Nav
* [ ] Tooltip for Nav items
* [ ] Ability for nav items to show icons or icon/name

### Layers 
* [ ] Layers: Name Layers
* [ ] Slides also have a data input
* [ ] Ability to change layer order

### Constrast
* [ ] Auto-window levels button: keyboard shortcut
* [ ] Synced Contrast when Image files are side by side
* [ ] Using thresholding - Have an option to set pixels to black or transparent

### Histogram
* [ ] Histogram with log-scale/linear selection
* [ ] Color code for histogram regions
* [ ] Transfer Function specification
* [ ] Histogram: Ignore value below a threshold

### View Rendering
* [ ] Header View: Ability to toggle between seeing only image, and seeing the header information i.e. pixel values, TE, TR, etc
* [ ] View: Slide by Slide - Multiple Image
* [ ] Interpolation for different planes - trilinear?
* [ ] Co-register across multiple images 
* [ ] Ability to rotate image data
* [ ] Zoom Box: Zoom map - When greatly zoom into an image have a map that shows you where you are zoomed
* [ ] Zoom: Create a zoom box for zooming
* [ ] Visualization for multiple things based on DiCOM data
* [ ] View: Add light map view
* [ ] Rotate images in 3D mode - Trilinear Interpolation - Show data in Arbitrary Place
* [ ] Activate code for simultaneous multi-plane view
* [ ] Image registration
* [ ] Color map scale bar
* [ ] Right click - Show all common options
* [ ] Averaging filter through slices 

### Viewer Tools
Measurement Tools: Line, Circle, Angle

### 3D Views
* [ ] Direct volume rendering of 3D Volumes

## Post-Processing Features
* [ ] Linear Map -> Removed points that are below some threshold

## Custom Processing Features
* [ ] Array Data Type - Allow manipulation of indices to access

## Testing
* [ ] Test Data Set - Add a way to access easily for debugging

## Misc
* [ ] Open-Source - Control - Licenses?
* [ ] Screenshot Option: And a place to hold screenshots
* [ ] Version Control - Undo/Redo feature

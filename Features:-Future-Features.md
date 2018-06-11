
# Features to be Implemented

## Segmentation Features
Version 0.1:
Major Features
* [ ] Segmentation based on multiple resolutions i.e. native, 2x, 4x, etc
* [ ] Show segmentation pixels based on resolution i.e. Grid view
* [ ] Update segmentation by individuals pixels
* [ ] Bezier Curves
* [ ] Laso Tool
* [ ] Interpolation of segmentations between slices
* [ ] Machine learning segmentation

Minor Features:
* [ ] Copy segmentation - For side by side
* [ ] Save segmentations - As tiff file
* [ ] Add the ability to output a TIFF for segmentations
* [ ] Ability to read in TIFF of segmentation (Supporting black-white color map)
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

## Viewer Features

### File Management
Version 0.1:
Major Features:
* [ ] Load RAW Data: Siemens in python
* [ ] Load RAW Data: GE in python
* [ ] Read in Mat Files
* [ ] Save DICOM data
* [ ] ROI: Save ROI data
* [ ] ROI: Load ROI data
* [ ] Ability to read compressed DICOMs

Minor Features:
* [ ] File viewer - Read file - Description
* [ ] File Browser: Show sequence description and number of file
* [ ] File Browser: Hover on file and show filename/etc.
* [ ] File Browser: Delete File
* [ ] File Browser: Add a file button
* [ ] Add File Load Indicator - Progress Bar
* [ ] File Browser: Batch Processing: Handle an array of DICOM data for data processing
* [ ] File Browser: Show Name under Image (Default is filename, but you can edit it)
* [ ] Import files/folder button

Version 0.2+
* [ ] Table/List view of patient/data

* [ ] Ability to organize data by patients
* [ ] Save/Load: Should be data saved in database associated with user account
* [ ] Listener - Watch for files in a folder, load new files as they are added to folder

### DICOM
Version 0.1
* [ ] Ability to change and save the dicom headers
* [ ] DICOM data remover 
* [ ] Using file information tab -> edit dicom information, then can save/copy dicom header

### Nav
Version 0.1
* [ ] Tooltip for Nav items
* [ ] Ability for nav items to show icons or icon/name

### Layers 
Version 0.1
* [ ] Layers: Name Layers
* [ ] Slides also have a data input
* [ ] Ability to change layer order

### Constrast
Version 0.1
* [ ] Auto-window levels button: keyboard shortcut
* [ ] Synced Contrast when Image files are side by side
* [ ] Using thresholding - Have an option to set pixels to black or transparent

### Histogram
Version 0.1
* [ ] Histogram with log-scale/linear selection
* [ ] Color code for histogram regions
* [ ] Transfer Function specification
* [ ] Histogram: Ignore value below a threshold

### View Rendering
Version 0.1
* [ ] Header View: Ability to toggle between seeing only image, and seeing the header information i.e. pixel values, TE, TR, etc
* [ ] View: Slide by Slide - Multiple Image
* [ ] Interpolation for different planes - trilinear?
* [ ] Co-register across multiple images 
* [ ] Ability to rotate image data
* [ ] Zoom Box: Zoom map - When greatly zoom into an image have a map that shows you where you are zoomed
* [ ] Zoom: Create a zoom box for zooming
* [ ] Visualization for multiple things based on DiCOM data
* [ ] Rotate images in 3D mode - Trilinear Interpolation - Show data in Arbitrary Place
* [ ] Activate code for simultaneous multi-plane view
* [ ] Image registration
* [ ] Color map scale bar
* [ ] Right click - Show all common options
* [ ] Averaging filter through slices 

Version 0.2:
* [ ] View: Add light map view

### Viewer Tools
Version 0.1
Measurement Tools: Line, Circle, Angle

### 3D Views
Version 0.1
* [ ] Direct volume rendering of 3D Volumes

## Post-Processing Features
Version 0.1
* [ ] SSFP Band Removal - Elliptical Signal Model, Sum of Squares, etc
* [ ] Parallel Imaging
* [ ] Linear Map -> Removed points that are below some threshold

Version 0.2 + 
* [ ] Compressed Sensing

## Testing
Version 0.1
* [ ] Test Data Set - Add a way to access easily for debugging
* [ ] Create Unit Tests

## Misc
Version 0.1
* [ ] Open-Source - Control - Licenses?
* [ ] Screenshot Option: And a place to hold screenshots

Version 0.2 +
* [ ] Version Control - Undo/Redo feature

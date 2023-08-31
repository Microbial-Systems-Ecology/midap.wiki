## Output folder structure

### Family Machine

The output folder structure is displayed for an example input-file `Pos1_GFP.tiff`. Here, the folder structure for only one channel is shown. The folder structure for all analyzed channels of a tiff-stack looks the same. 

```bash
├── Pos1_GFP.tiff
├── cell_number.csv
├── cut_im
│   ├── Pos1_GFP_frame000_cut.png
│   ├── ...
├── raw_im
│   ├── Pos1_GFP_frame000.png
│   ├── ...
├── seg_im
│   ├── Pos1_GFP_frame000_seg.tif
│   ├── ...
├── seg_im_bin
│   ├── Pos1_GFP_frame000_seg_bin.png
│   ├── ...
└── track_output
    ├── label_stack.h5
    ├── raw_inputs.h5
    ├── segmentations.h5
    └── track_output.csv
```

### Mother Machine

The output folder structure is displayed for an example input-file `Pos1_GFP.tiff`. Here, the folder structure for only one channel is shown. The folder structure for all analyzed channels of a tiff-stack looks the same. 

```bash
├── Pos1_GFP.tiff
├── raw_im
│   ├── Pos1_GFP_frame000.png
│   ├── ...
├── combined_lineages.csv
├── chamber_0
│   ├── cell_number.csv
│   ├── cut_im
│   |   ├── Pos1_GFP_frame000_cut.png
│   |   ├── ...
│   ├── seg_im
│   |   ├── Pos1_GFP_frame000_seg.tif
│   |   ├── ...
│   ├── seg_im_bin
│   |   ├── Pos1_GFP_frame000_seg_bin.png
│   |   ├── ...
│   └── track_output
│       ├── label_stack.h5
│       ├── raw_inputs.h5
│       ├── segmentations.h5
│       └── track_output.csv
├── ...
└── chamber_n
    ├── ...
```


## Output files and folders

### cell_number.csv

### ```cut_im```: cut out images
Cut out of the raw image saved as png-file. Each file contains one time frame.

### ```raw_im```: raw images
Raw image saved as png-file. Each file contains one time frame.

### ```seg_im```: segmentation images
Labeled segmentation (each cell has own ID) of the raw image saved as tif-file. Each file contains one time frame.

### ```seg_im_bin```: binary segmentation images
Binary segmentation (**no** cell ID) of the raw image saved as tif-file. Each file contains one time frame.

### Tracking output

1. ```label_stack.h5```<br/>
Contains numpy array of size (n, img_dim_1, img_dim_2) (n: number of frames, img_dim_1: image size 1st dimension, img_dim_2: image size 2nd dimension). The array contains the results of the tracking where each cell is tracked with one cell ID across all time frames.

2. ```raw_inputs.h5```<br/>
Contains numpy array of size (n, img_dim_1, img_dim_2) (n: number of frames, img_dim_1: image size 1st dimension, img_dim_2: image size 2nd dimension). The array contains all raw images  of the input image stack.

3. ```segmentations.h5```<br/>
Contains numpy array of size (n, img_dim_1, img_dim_2) (n: number of frames, img_dim_1: image size 1st dimension, img_dim_2: image size 2nd dimension). The array contains all labeled segmentations of the image stack.

4. ```track_output.csv```<br/>

The csv table contains information about all cells in all images (frames). Each entry of the table corresponds to a specific cell in the `label_stack.h5` with the respective `trackID` and `frame` number. 

The following features are provided per cell and time frame:

- `frame`: Time frame in the image sequence (starts at 0 and goes as far up as your number of time frames).
- `labelID`: ID of the object in the current time frame. Ranges from 1 .. number_of_objects in the current time frame.
- `lineageID`: ID of the linage. All cells that are children of a certain object should have the same lineageID. A value of -1 indicates a false detection.
- `trackID`: Unique track ID across timeframes. ID stays the same for one cell over all timeframes where it is present. Events like appearance, disappearance and division will start a new track. A value of -1 indicates a false detection.
- `x`: X-position in image.
- `y`: Y-position in image.
- `area`: Number of pixels of the region.
- `intensity_mean`: Value with the mean intensity in the region.
- `intensity_min`: Value with the least intensity in the region.
- `intensity_max`: Value with the greatest intensity in the region.
- `minor_axis_length`: The length of the minor axis of the ellipse that has the same normalized second central moments as the region.
- `major_axis_length`: The length of the major axis of the ellipse that has the same normalized second central moments as the region.

Only for fluorescence change analysis:
- `mean_norm_intensity_CHANNEL`: Mean intensity of cell for respective channel based on normalized image. This column is **only** added to the tracking output of the phase channel and for each fluorescence channel in the dataset one column is added. 
- `mean_raw_intensity_CHANNEL`: Mean intensity of cell for respective channel based on original image. This column is **only** added to the tracking output of the phase channel and for each fluorescence channel in the dataset one column is added.
<br/>
<br/>
5. ```combined_lineages.csv```<br/>
The csv file is only available for the Mother Machine analysis. The csv table contains information about all cells in all images (frames) of all chambers. It is the concatenation of all `track_output.csv` files of all chambers, where an additional `chamber` column was added.


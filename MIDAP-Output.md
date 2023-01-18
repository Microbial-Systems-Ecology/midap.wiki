## Output folder structure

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
    ├── inputs_all_red.npz
    ├── label_stack_delta.h5
    ├── raw_inputs_delta.h5
    ├── results_all_red.npz
    ├── segmentations_delta.h5
    └── track_output_delta.csv
```

## Output files

### cell_number.csv

### Cutout images

### Raw images

### Segmentation images

### Binary segmentation images

### Tracking output

1. inputs_all_red.npz

2. label_stack_delta.h5

3. raw_inputs_delta.h5

4. results_all_red.npz

5. segmentations_delta.h5

6. track_output_delta.csv

The csv table contains information about all objects (cells) that were segmented. Each row contains the information about one specific cell (xxxxx) on one specific image (frame). If tracking was done, it also contains the tracking ID. 

The following features are provided:
TABLE 



***

# ...




***

# ...


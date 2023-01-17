1. Start pipeline as described above.

2. Select the data type<br/>
<img src="images/window_1.png" alt="window 1" width="300"/><br>

3. In case of family or mother machine, please select/add:
- the **part of the pipeline** you want to run
- the **frame numbers** to be analyzed
- **path** to the folder containing the data (tiff-stacks)
- **filetype** of the input files
- **identifiers** of position/experiment
- a comma separated **list of additional channels**
- [optional] **modified methods** for chamber cutout and segmentation (more information: [Modularity](#modularity-of-the-pipeline))
- whether **deconvolution** of the raw images should be applied.<br/>
<img src="img/window_chamber_new.png" alt="drawing" width="500"/><br>
The pipeline requires grayscale tiff-stacks as input files.
By default the phase images are not segmented. In case you would like to do cell segmentation and tracking for your phase images, place click the box next to the respective field.
**Please note:** all input fields are case sensitive!

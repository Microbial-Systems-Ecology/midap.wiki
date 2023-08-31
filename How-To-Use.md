### How to use the pipeline

1. Activate the virtual environment:

```
conda activate midap
```

2. Once the environment is activated, you can run the module from anywhere via `midap`. The module accepts arguments and has the following signature:

```
usage: midap [-h] [--restart [RESTART]] [--headless] [--loglevel LOGLEVEL] [--cpu_only] [--create_config]

Runs the cell segmentation and tracking pipeline.

optional arguments:
  -h, --help           show this help message and exit
  --restart [RESTART]  Restart pipeline from log file. If a path is specified the checkpoint and settings file will be restored from the path, otherwise the current working directory is
                       searched.
  --headless           Run pipeline in headless mode, ALL parameters have to be set prior in a config file.
  --loglevel LOGLEVEL  Set logging level of script (0-7), defaults to 7 (max log)
  --cpu_only           Sets CUDA_VISIBLE_DEVICES to -1 which will cause most! applications to use CPU only.
  --create_config      If this flag is set, all other arguments will be ignored and a 'settings.ini' config file is generated in the current working directory. This option is meant
                       generate config file templates for the '--headless' mode. Note that this will overwrite if a file already exists.
```

**All following steps will be repeated for each position/experiment in your target folder!**

3. Select the input data type, the target folder containing the data, the file format and the identifier of the position/experiment:<br/>
<img src="images/window_1.png" alt="window 1" width="400"/><br>

4. In case of `Family_Machine` or `Mother_Machine`, please select/add:
- **Part of the pipeline** you want to run
- **Frame numbers** to be analyzed
- **Identifier** of the phase channel
- Comma separated **list of additional channels**
- [optional] **Modified methods** for chamber cutout, segmentation and tracking (more information: [Modularity](https://github.com/Microbial-Systems-Ecology/midap/wiki/Modularity))
- Select whether **deconvolution** of the raw images should be applied.<br/>
<img src="images/window_2.png" alt="window 2" width="500"/><br>

By default the phase images are not segmented. In case you would like to do cell segmentation and tracking for your phase images, please click the box next to the respective field.<br>
**Please note:** all input fields are case sensitive! <br>
**Advanced options:** There are a couple of advanced options which are explained in section below. These options can differ between the data types `Family_Machine` and `Mother_Machine`

5. Select chamber/region to analyze with the interactive cutout:<br/>
For data type `Family_Machine`, you can select a single chamber:<br/>
<img src="images/window_3.png" alt="window 3" width="500"/><br>
For data type `Mother_Machine`, you can should select the first chamber from the left that contains cells, all other chamber to the right of the selected chamber should be recognized automatically (this can take several seconds). If not all chambers are recognized, try to slightly resize the selected region: <br/>
<img src="images/window_3_1.png" alt="window 3 1" width="500"/><br>

6. Select the model weights for the cell segmentation per channel:<br/>
<img src="images/window_4.png" alt="window 4" width="500"/><br>

### Advanced options

The advanced options of the pipeline include experimental options and options that most people don't use in a normal run of the pipeline. They are inside a collapsible at the bottom of the second window.

<img src="images/advanced_options.png" alt="advanced options" width="500"/><br>

In the first section, one can select which output files should be kept. Note that this does not reduce the memory necessary during the run, but just automatically deletes files after a successful run! By using the checkboxes one can choose the following:

- "Original file copy": This is a copy of the original image stack used to run the pipeline
- "Raw images": These are the extracted images from the stack used for the pipeline.
- "Cut images": These are the images that where cutout from the raw images after the box selection.
- "Segmented images (labeled)": The segmented images as `.tif` file, where each cell is segmented by a label.
- "Segmented images (binary)": The segmented images as `.png` file, where each cell is segmented in binary mode for visualization.
- "Segmented images (tracking)": A copy of the segmeted label images that can be used to match the image stack of the tracking output back to the original segmentation.

In the image thresholding section, one can select a brightness threshold that will be applied to all images before they enter the segmentation entworks. Note that the saved images will not be thresholded, but have the original brighness. In the `notebook` folder is a notebook that can help with the selection of an appropriate threshold. Brightness-thresholding works by clipping the dynamic range of the image. E.g. assuming the brightness range of the original image is 0 to 1, choosing a value of 0.75 means that all pixel values above 0.75 will be set to 0.75.

The remove border cell checkbox is only available for the `Family_Machine` data type. It will remove all cells that touch the border of the image. This is useful if the cells are not fully visible in the image.

The **Fluorescence change analysis** checkbox will trigger postprocessing for datasets containing cells with changing fluorescence. More information can be found here: [MIDAP Output](https://github.com/Microbial-Systems-Ecology/midap/wiki/MIDAP-Output).

For the `Mother_Machine` data type, one can choose to mark the top-most or bottom-most cell in the tracking file. This can be used to indicate the mother cell.



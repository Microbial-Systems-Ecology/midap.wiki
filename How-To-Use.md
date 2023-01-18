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

4. In case of `Family_Machine`, please select/add:
- **Part of the pipeline** you want to run
- **Frame numbers** to be analyzed
- **Identifier** of the phase channel
- Comma separated **list of additional channels**
- [optional] **Modified methods** for chamber cutout, segmentation and tracking (more information: [Modularity](https://github.com/Microbial-Systems-Ecology/midap/wiki/Modularity))
- Select whether **deconvolution** of the raw images should be applied.<br/>
<img src="images/window_2.png" alt="window 2" width="500"/><br>

By default the phase images are not segmented. In case you would like to do cell segmentation and tracking for your phase images, please click the box next to the respective field.<br>
**Please note:** all input fields are case sensitive!

5. Select chamber/region to analyze with the interactive cutout:<br/>
<img src="images/window_3.png" alt="window 3" width="500"/><br>

6. Select the model weights for the cell segmentation per channel:<br/>
<img src="images/window_4.png" alt="window 4" width="500"/><br>

## Standard Installation

The installation was tested on macOS Ventura (13.0), Ubuntu 22.04 and WSL II on Win 11. The standard installation does support GPUs on Mac computers with Apple silicon or AMD GPUs. In case you have an older macOS version installed, please make sure to upgrade to the latest one.

1. Clone the repo, navigate to the directory containing the pipeline `cd midap`.

2. Create and activate the conda environment:

```
conda create --name midap python=3.10
conda activate midap
pip install -e .
```

3. Once the conda environment is activated, you can run the module from anywhere via `midap`. The module accepts arguments and has the following signature:

```
usage: midap [-h] [--restart [RESTART]] [--headless] [--loglevel LOGLEVEL] [--cpu_only] [--create_config]

Runs the cell segmentation and tracking pipeline.

optional arguments:
  -h, --help           show this help message and exit
  --restart [RESTART]  Restart pipeline from log file. If a path is specified the checkpoint and settings file will be
                       restored from the path, otherwise the current working directory is searched.
  --headless           Run pipeline in headless mode, ALL parameters have to be set prior in a config file.
  --loglevel LOGLEVEL  Set logging level of script (0-7), defaults to 7 (max log)
  --cpu_only           Sets CUDA_VISIBLE_DEVICES to -1 which will cause most! applications to use CPU only.
  --create_config      If this flag is set, all other arguments will be ignored and a 'settings.ini' config file is
                       generated in the current working directory. This option is meant generate config file templates
                       for the '--headless' mode. Note that this will overwrite if a file already exists.
```

Running the pipeline for the first time will automatically download the necessary files. These files are a few GB and might take some time.

### Common issues

If the installation does not work, try to remove the existing environment and build it from scratch:

```
conda env remove --name midap
conda env create -f environment.yml
```

If this does not fix your problems, please create an issue on the github page.

## Installation with GPU support

The latest versions of MIDAP automatically install all packages with GPU support. So no longer a separate installation for GPU support is required.






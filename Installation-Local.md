## Standard Installation

The installation was tested on macOS Sequoia (15.1) and Ubuntu 22.04.

MIDAP requires Python 3.10. To create an environemnt with the right Python version, please use conda. Further instructions for the download of miniconda can be found [here](https://docs.anaconda.com/miniconda/install/).

### Installation with pip

Create a conda environment and install midap with pip within the conda environment:
```
conda create --name midap python=3.10
conda activate midap
pip install midap
```

### Clone of GitHub repository and installation with pip

In case you want to download the source code, you can also clone the repository and then install MIDAP using pip:

1. Clone of GitHub repository:
- Clone the repo, navigate to the directory containing the pipeline `cd midap`.
- Download the [latest release](https://github.com/Microbial-Systems-Ecology/midap/releases) and unpack the tar.gz-file. Then navigate to the unpacked directory using the command line `cd midap-VERSION` (and add your version number).

2. Create and activate the conda environment:

```
cd midap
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






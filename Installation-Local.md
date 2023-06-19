## Standard Installation

The installation was tested on macOS Big Sur (11.6.7), Ubuntu 22.04 and WSL II on Win 11. Note that the standard installation does **not** support GPUs. If you want to run the pipeline with GPU support, please have a look at the relevant sections below.

1. Clone the repo, navigate to the directory containing the pipeline `cd midap`.

2. Create and activate the conda environment:

```
conda env update -f environment.yml
conda activate midap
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

It is not possible to have `tensorflow` and `pytorch` installed in the same environment without building the packages from source. Therefore, installing the environment with GPU support will only install `tensorflow` and models like `omnipose` that rely on `pytorch` won't be available. If you need both packages build with GPU support, please build them from source into a new environment.

### Installation for Macs with Apple silicon (M1 or M2 chips)

If you are not sure if you have an M1 or M2 mac, please execute the following line in a terminal

```
if [[ ${OSTYPE} = darwin* ]] && [[ $(uname -m) == "arm64" ]]; then echo "M1"; fi 
```

if it prints "M1" in your terminal, you have Apple silicon in your Mac and can proceed here, otherwise go to the Mac and Linux instructions.

1. Clone the repo, navigate to the directory containing the pipeline `cd midap` and download model weights and example files from polybox `./download_files.sh`. You can skip the download if you already downloaded the files for the standard installation.

2. Go to the directory containing the environment file for the GPU environment via `cd ./gpu_install/mac_arm_conda`. Create the conda environment (if miniconda is missing, it will ask you to install it):

```
./install_midap_gpu.sh
```

3. Tha package can be used and executed with the `~/miniconda/envs/midap_gpu/bin/midap` command (see step 3 of the standard installation). Note that you need to include the full path if `miniconda` is not your default conda. Alternatively, you can activate the conda environment with the commands

```
source ~/miniconda/bin/activate
conda activate midap_gpu
```

### Installation for Linux and Macs with Intel chips

1. Clone the repo, navigate to the directory containing the pipeline `cd midap` and download model weights and example files from polybox `./download_files.sh`. You can skip the download if you already downloaded the files for the standard installation.

2. Go to the directory containing the environment file for the GPU environment via `cd ./gpu_install/linux_mac_intel`. Create and activate the conda environment:

```
conda env update -f environment_gpu.yml
conda activate midap_gpu
```

3. Tha package can be used and executed with the `midap` command (see step 3 of the standard installation).





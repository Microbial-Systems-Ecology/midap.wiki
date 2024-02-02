You can train the standard MIDAP UNet for segmentation from scratch, finetune existing models or train custom UNets and easily add them to the pipeline. All scripts for running the training can be found in the following directory: `midap/training`.

## Training models with MIDAP

The directory `midap/training` concerns the customization of the segmentation models used in the MIDAP pipeline. You can:

- Pre-process new training data.
- Visualize the preprocessed data.
- Train standard models from scratch.
- Finetune the parameters from standard UNets.
- Create and train your own models.

For both family and mother machine.

### Preparation

#### Family Machine

To download example data that can be used to run the scripts and notebooks run
```
./download_data.sh
```

The structure of the directory looks as follows:
```bash
├── ...
├── Caulobacter-crescentus
│   └── CB15
│       └── mKate2
│           ├── flagellarKO
│           │   ├── ...
│           │   ├── VP_img_1_raw.tif
│           │   └── VP_img_1_seg.tif
├── ...
```

For each cell type and used imaging technique you find a pair of the raw image `_raw.tif` and the corresponding segmentation image `_seg.tif` stored within the same folder. In case you want to train your own models, you need to store your data (pairs of raw and segmentation images) in the same way.

#### Mother Machine

The mother machine uses the training data of the Delta models, a zip file of the images can be found in this 
[Google Drive](https://drive.google.com/drive/folders/1f2t71M-dkxKzdl-xfzHo195SnKAuisMl). Download `training_mothermachine.zip` 
and unpack it. We only need the `training/segmentation_set/train` folder, the rest can be deleted. 
If you want to add your own training data, you need to provide images of individual chambers, the segmentations and 
weight maps for the loss. The file directory needs to have the following structure:

```bash
train
├── img
│   ├── sample_00001.png
│   ├── ...
├── seg
│   ├── sample_00001.png
│   ├── ...
├── wei
│   ├── sample_00001.png
│   ├── ...
```

The same file name has to be used in all three directories for one image. The images in the `img` directory are the 
original images, the images in the `seg` directory are the corresponding segmentations and the images in the `wei`
directory are the weight maps for the loss. The weight maps have to be supplied, but can be a constant image. 

### Data Pre-processing

#### Family Machine

To train or finetune models you need at least one original image and the corresponding segmentation (labels). After 
downloading the example data, you can find an example of such an original image in 
`training_data/ZF270g/orig_img/img/pos33-eGFP_dual-A10200_cut.png` and an example of the segmentation in 
`training_data/ZF270g/orig_img/mask/pos33-eGFP_dual-A10200_seg_2.png`. The pre-processing step is included in the model training and does not have to be executed separately.

We provide a simple example in the jupyter notebook [preprocess.ipynb](https://github.com/Microbial-Systems-Ecology/midap/tree/main/training/notebook/preprocess.ipynb). 
After preprocessing the data, you can visualize the generated training data in the 
[traindata_visualization.ipynb](https://github.com/Microbial-Systems-Ecology/midap/tree/main/training/notebook/traindata_visualization.ipynb) notebook. 

#### Mother Machine

Data preprocessing is not necessary for the mother machine, as single images can't be cut further.

### Model training and testing

#### Family Machine

The training of models can be done with the `train_family_machine.py` script. This script takes various command line arguments 
and the signature can be displayed with `python train_family_machine.py --help`. 

To start a training run for all pairs of images of one folder, type the following:

```
python train.py <path/to/your/images/*raw.tif
```
The default parametrization results in the generation of 250 training images per input image and epoch. You can increase this number by an increase of `--n_repeats`.

Additionally, we provide the notebook 
[training_family_machine.ipynb](https://github.com/Microbial-Systems-Ecology/midap/tree/main/training//notebook/training_family_machine.ipynb) that includes more details about the model training. Using this script 
you can either train the standard UNet from scratch, finetune weights that are already in the pipeline or train custom 
models. After the model is trained, you can perform some tests with the notebook 
[test_models_family_machine.ipynb](https://github.com/Microbial-Systems-Ecology/midap/tree/main/training/notebook/test_models_family_machine.ipynb).

**Note:** Training models can be computationally intense. Using the example data, a single epoch on Euler with 
4CPUs (no GPU) and 8GB RAM takes ~1.5 hours, leading to a total training time of more than one day. You can drastically 
decrease this time by using a GPU or increasing the number of CPU cores.

#### Mother Machine

The training of models can be done with the `train_mother_machine.py` script. This script takes various command line arguments 
and the signature can be displayed with `python train_mother_machine.py --help`. 

Per default, all images in the directories are used and the training is done for 5 epochs with a batch size of 32.

Additionally, we provide the notebook 
[training_mother_machine.ipynb](https://github.com/Microbial-Systems-Ecology/midap/tree/main/training//notebook/training_mother_machine.ipynb) that includes more details about the model training. Using this script 
you can either train the standard UNet from scratch, finetune weights that are already in the pipeline or train custom 
models. After the model is trained, you can perform some tests with the notebook 
[test_models_mother_machine.ipynb](https://github.com/Microbial-Systems-Ecology/midap/tree/main/training/notebook/test_models.ipynb).

**Note:** Training models can be computationally intense. Using the example data, a single epoch on Euler with 
4CPUs (no GPU) and 8GB RAM takes ~1 hours, leading to a total training time of more than one day. You can drastically 
decrease this time by using a GPU or increasing the number of CPU cores.

#### Implementing custom models

The `custom_model.py` script includes and example of a possible customized model. The simplest way to create a new 
model is to copy this example and just replace the layer in the `__init__` method. However, you can also change the 
optimizer, etc. Just make sure that you do not change the trace of the inputs as well as the `save` method to stay 
compatible with the rest of the pipeline.

### Adding models to MIDAP

Once you have trained your own models, you can add them to the MIDAP pipeline. In case that you trained or fine-tuned a 
standard UNet you can simply add the weights to the `../model_weights/model_weights_family_mother_machine/` directory 
or the corresponding mother machine directory
and the model will be displayed in the selection of models for the default segmentation method. If you trained a 
custom model, the easiest way to add it to the pipeline is if you saved it as a model, i.e. setting the `--save_model` 
flag in the `train.py` script. Then you can create a new segmentation subclass following the description ([Modularity](https://github.com/Microbial-Systems-Ecology/midap/wiki/Modularity)). In your new class set 
```
self.segmentation_method = tf.keras.models.load_model(<path_to_model>)
```
where `<path_to_model>` is the path where you saved the model.

### Omnipose

MIDAP also contains finetuned versions of the Omnipose models `bact_fluor_omni` and `bact_phase_omni`. The finetuning of Omnipose models is not as straightforward with the package as the UNet finetuning, because it relies on the command line interface of Omnipose. More information about this can be found inside the `cellpose` directory of the `training` folder. 

The available finetuned models were trained in the same way as described in the Omnipose paper and [website](https://omnipose.readthedocs.io/training.html), once for fluorecence and once for phase channels. For this we downloaded the entire dataset and retrained the model. Afterwards we trained the model in the same way for another 50 epochs where we replaced the original datasets with the training data of MIDAP. 

### StarDist

Once you have trained your own StarDist models, you can add them to the MIDAP pipeline. To do so, generate a new folder in the following directory: `../model_weights/model_weights_stardist/`. Please choose a clearly assignable name for your folder (like the species you used for training the model). Within this created folder place the following files: config.json, thresholds.json, weights_last.h5
The folder structure should look as follows:
```bash
├── ...
├── model_weights
│   └── model_weights_stardist
│       └── my_new_model
│           ├── config.json
│           ├── thresholds.json
│           └── weights_last.h5
├── ...
```
These three files are needed to define and load a self-trained StarDist model. Once your files have been added to the folder, your StarDist model should show up during the selection process.
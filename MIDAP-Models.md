## New Models

Since MIDAP version 0.4, all models trained with the `train.py` script, generate and `.ini` file that holds all the relevant information about the model. These config files are downloaded with the model weights and can be found in the `model_weights` directory. Therefore the naming convention for new models is fairly free. The naming should follow these minimal guidlines `model_weights_{name}_{version}.h5`, where the `name` should be something human understandable that gives some information about the model. The `version` should be of the format `vxx.x` or `vxx`. Note that you should only increment the version if the models are very similar, if a completely new model is trained, give it a new name as well. The config file has the same name but uses the suffix `.ini`. Note that you can also add custom information to the `.ini` file, such as the creator, date or a paragraph that describes additional details, the format is simple and follows the standard python [`configparser`](https://docs.python.org/3/library/configparser.html).

## Legacy models

The legacy models are models that where trained prior to MIDAP version 0.4. Their `.ini` file just refers to this page. The relevant information can be found in the table below:

<html>
<body>
<!--StartFragment-->

Old model name | Model name * | Data acquired by * | Data acquired in * | Additional information about experiment | Additional information about data (microscope, objective, etc.) | Additional information about model | Comment
-- | -- | -- | -- | -- | -- | -- | --
CB15-WT | Caulobacter-crescentus-CB15_mKate2_v01 | Glen Dsouza | June 2019 |   |   |   |  
CB15-flgH | Caulobacter-crescentus-CB15-flagellarKO_mKate2_v01 | Vanessa Povolo | December 2019 | Flagellar KO |   |   |  
Ecoli | Escherichia-coli-MG1655_GFP_v01 | Emanuele Fara |   |   |   |   |  
Ecoli-PH | Escherichia-coli-MG1655_PH_v01 | Glen Dsouza | January 2019 |   |   |   |  
FS144 | Vibrio-ordalii-FS144_mCherry_v01 | Glen Dsouza | June 2020 |   |   |   |  
LpEc | Escherichia-coli-MG1655_Lactobacillus-plantarum-WCFS1_PH_v01.1 | Olga Schubert | November 2021 | Experiment ID: MM03 (pos1, frame 45) | Casablanca, 100X |   | Oschmann Franziska (ID) , I think this was trained on a PHASE image containing both, E. coli and L. plantarum cells. Could you please confirm?
Ecoli_Olga_ero_trans | Escherichia-coli-MG1655_Lactobacillus-plantarum-WCFS1_PH_v01.2 | Olga Schubert | November 2021 | Experiment ID: MM03 (pos1, frame 45) | Casablanca, 100X | Removed some layers surrounding cells to better isolate individual cells. Segmented cells are now smaller than in reality. | Oschmann Franziska (ID) , I think this was trained on a PHASE image containing both, E. coli and L. plantarum cells. Could you please confirm?
ZF270 | Vibrio-cyclitrophicus-ZF270_GFP_v01 | Glen Dsouza | June 2020 |   |  

<!--EndFragment-->

### Modularity of the Pipeline

It is possible to define custom methods for the chamber cutout, the cell segmentation and the tracking. All classes below need to have a class attribute `supported_setups` that is a list of supported data types. Currently, it can contain `"Family_Machine"`, `"Mother_Machine"` or both. It has to be a list and only classes with such an attribute that contain the given data type will be listed in the dropdown menus of the GUI.

#### Chamber cutout

To define a custom method for the chamber cutout for the "Family_Machine" data type, you can start by copying the `interactive_cutout.py` file in the `midap` package:

```
cd midap/imcut
cp interactive_cutout.py <your_filename>.py
```
In the copied file, change the name of the class from `InteractiveCutout` to your own class. Choose a descriptive name as the name of this class will be shown in the dropdown menu of the GUI to select the method. Then you can overwrite the `cut_corners` method with your own method. Note that you should not add additional arguments to the method and the method has to set the attribute `self.corners_cut` the cutout corners.

The same applies for the "Mother_Machine" data type. However, when overwriting the `cut_corners` method, you also have to set the `offsets` attribute of the class that contains offsets of the original cut chamber to the other chambers (in pixels).

#### Cell Segmentation

To define a custom method for the cell segmentation, you can start by copying the `unet_segmentator.py` file in the `midap` package:

```
cd midap/segmentation
cp unet_segmentator.py <your_filename>.py
```
In the copied file, change the name of the class from `UNetSegmentation` to your own class. Choose a descriptive name as the name of this class will be shown in the dropdown menu of the GUI to select the method. Then you can overwrite the `set_segmentation_method` method with your own method. Note that you should not add additional arguments to the method and the method has to set the attribute `self.segmentation_method` to a method that performs the cell segmentation.

#### Tracking

To define a custom method for the cell tracking, you can start by copying the `deltav2_tracking.py` file in the `midap` package:

```
cd midap/tracking
cp deltav2_tracking.py <your_filename>.py
```
In the copied file, change the name of the class from `DeltaV2Tracking` to your own class. Choose a descriptive name as the name of this class will be shown in the dropdown menu of the GUI to select the method. Then you can overwrite the `load_model` method with your own method. Note that you should not add additional arguments to the method and the method has to set the attribute `self.model` to a model that performs the cell tracking. This model should be callable like the DeltaV2 model (see the [paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1009797) for more information). You can make use of all the attributes that the base class (`DeltaTypeTracking` defined in `base_tracking.py`) sets in its constructor.

The scripts for manual correction and visualization use the Python package napari. The script can be run via the `correct_segmentation` command which has the following signature:

```
usage: correct_segmentation [-h] --path_img PATH_IMG --path_seg PATH_SEG

optional arguments:
  -h, --help           show this help message and exit
  --path_img PATH_IMG  Path to the folder with the cropped images.
  --path_seg PATH_SEG  Path to segmentation folder.
```

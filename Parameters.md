# Parameters
Each workflow contains parameters which can be adjusted in a configuration file or in the graphical user interface of msiFlow.

## IF Segmentation Workflow
| Parameter | Type | Default Value | Description |
| --------- | ---- | ------------- | ----------- |
| threshold_algorithm | categorical | `otsu` | select a thresholding algorithm for segmentation from the following: `otsu` `yen` `isodata` `mean` `minimum` `triangle`|
| gauss_sigma | numeric  | `1` | sigma of Gaussian filter  |
| min_size | numeric  | `10` | min. object size in pixels in the segmentation |
| img_channels_to_segment | string | `1` | comma-separated list of image channels to segment in the TIF stacks  |

## Molecular Heterogeneity Workflow
ToDo

## Molecular Signatures Workflow
ToDo

## MSI IF Registration Workflow
ToDo

## MSI Preprocessing Workflow
ToDo

## MSI Segmentation Workflow
ToDo

## Region Group Analysis Workflow
ToDo
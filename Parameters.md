# Parameters
Each workflow contains parameters which can be adjusted in a configuration file or in the graphical user interface of msiFlow. Every workflow directory contains a data subfolder with an example **config.yaml**.

**Important note:** One common parameter of all workflows is `data` which defines the path to the input files. This parameter is only intended for the **local version** of msiFlow. In the Docker version the data path is specified in the command which launches the graphical user interface or the command which executes a workflow using the command-line interface. Therefore don't change this parameter in the Docker version!

## IF Segmentation Workflow
| Parameter | Type | Default Value | Description |
| --------- | ---- | ------------- | ----------- |
| threshold_algorithm | categorical | `otsu` | select a thresholding algorithm for segmentation from the following: `otsu` `yen` `isodata` `mean` `minimum` `triangle`|
| gauss_sigma | numeric  | `1` | sigma of Gaussian filter  |
| min_size | numeric  | `10` | min. object size in pixels in the segmentation |
| img_channels_to_segment | string | `1` | comma-separated list of image channels to segment in the TIF stacks  |

## Molecular Heterogeneity Workflow
| Parameter | Type | Default Value | Description |
| --------- | ---- | ------------- | ----------- |
| dot_size | | | |
| metric | | | |
| n_neighbors | | | |
| min_dist | | | |
| use_model | | | |
| min_samples | | | |
| min_cluster_size | | | |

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
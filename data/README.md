# Data Directory

This directory contains all data files for the PV thermal defect recognition project.

## Structure

- **raw/**: Original, unprocessed thermal images as received from data sources. These files should not be modified during preprocessing.
- **processed/**: Preprocessed images that have been normalized, filtered, and prepared for model training. Generated from raw data through preprocessing pipelines.
- **labels/**: Ground truth annotations, including bounding boxes, segmentation masks, or classification labels corresponding to the thermal images.

## Notes

- Raw data files should be preserved in their original format.
- Processed data is typically generated programmatically and may be regenerated from raw data.
- Label files should maintain consistent naming conventions matching their corresponding image files.


# Garment Labeling with FiftyOne & CVAT

## Overview
This is a project designed to streamline the process of curating and labeling large fashion datasets. It leverages AI (CLIP embeddings) to cluster unlabeled images, allowing for efficient human-in-the-loop labeling and validation.

## Workflow
1.  **Ingest**: Load raw unlabeled images.
2.  **Cluster**: Automatically group visually similar garments using CLIP embeddings.
3.  **Export**: Save specific clusters for manual annotation (e.g., using CVAT).
4.  **Import**: Load labeled data (COCO format) back into the system for validation.
5.  **Merge**: Combine new labeled batches with the existing training dataset.

## Project Structure
- `demo.ipynb`: Main notebook demonstrating the workflow.
- `subset/`: Directory where the images for processing are stored.
- `to_label/`: Directory where clusters are exported for labeling.
- `garment_appended_training_set`: Master directory where images & COCO json annotations will be stored
- `garments_labeled/`: Directory containing labeled images & COCO json annotations from CVAT.
- `garments_labeled_v2/`: Directory containing more labeled images & COCO json annotations from CVAT.This is for demonstrating merging 2 datasets
- `MIT License`


## Setup
1.  Clone the repository.
2.  Install the required dependencies:
    ```bash
    pip install fiftyone 
    ```
3.  Ensure your data is placed in the correct directories (see Project Structure).
4.  Run the `demo.ipynb` notebook.

## Usage
- **Data Preparation**: The notebook contains a subset of images from the [DeepFashion2 Resized to 256x256 dataset](https://www.kaggle.com/datasets/thusharanair/deepfashion2-256x256/data)
- **Visualization**: FiftyOne App is launched to visualize clusters and labeled data.
- **Export/Import**: Tools are provided to export views for labeling and import the results.

## Requirements
- Python 3.8+
- FiftyOne


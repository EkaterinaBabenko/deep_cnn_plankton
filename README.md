# Automatic Plankton Recognition

Deep learning project to automatically recognize lake plankton from microscopy images, using the ZooLake dataset.

## Models

- A CNN built from scratch (baseline), with and without data augmentation
- A ResNet18 pretrained on ImageNet: frozen, then fine-tuned

## Results (10 vs 35 classes, test set)

| Modèle | Accuracy 10 classes | Accuracy 35 classes | F1 macro 10 classes | F1 macro 35 classes |
|---|---|---|---|---|
| Baseline | 0,938 | 0,828 | 0,932 | 0,613 |
| Baseline + augmentation | 0,940 | 0,844 | 0,931 | 0,594 |
| ResNet18 (frozen) | 0,908 | 0,801 | 0,909 | 0,599 |
| ResNet18 (fine-tuned) | 0,992 | 0,960 | 0,992 | 0,850 |

## Repository structure

- DM_CNN_BABENKO_Ekaterina.ipynb: main notebook (10 classes)
- 35_classes.ipynb: extension to the 35 classes of ZooLake
- graphs/: figures obtained

## Data

The images are not included in this repository. Download the ZooLake dataset and place it in "data/" next to the notebooks. The official train/validation/test split of the authors is used.

## Requirements

Python, PyTorch, torchvision, NumPy, Matplotlib, scikit-learn, Jupyter.

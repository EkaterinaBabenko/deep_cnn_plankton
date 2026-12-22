# Automatic Plankton Recognition

Deep learning project to automatically recognize lake plankton from microscopy images, using the ZooLake dataset.

## Models

- A CNN built from scratch (baseline), with and without data augmentation
- A ResNet18 pretrained on ImageNet: frozen, then fine-tuned

## Results (10 classes, validation set)

| Model | Accuracy | Macro F1 |
|---|---|---|
| Baseline CNN | 0.882 | 0.871 |
| Baseline CNN + augmentation | 0.914 | 0.902 |
| ResNet18 (frozen) | 0.863 | 0.856 |
| ResNet18 (fine-tuned) | 0.989 | 0.987 |

## Repository structure

- DM_CNN_BABENKO_Ekaterina.ipynb: main notebook (10 classes)
- 35_classes.ipynb: extension to the 35 classes of ZooLake
- graphs/: figures obtained

## Data

The images are not included in this repository. Download the ZooLake dataset and place it in "data/" next to the notebooks. The official train/validation/test split of the authors is used.

## Requirements

Python, PyTorch, torchvision, NumPy, Matplotlib, scikit-learn, Jupyter.

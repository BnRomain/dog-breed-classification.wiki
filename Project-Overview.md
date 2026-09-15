# Project overview

## 📚 Context

The project is the assessment of the **Introduction to Machine Learning** course of the MAM3 year (Applied Mathematics and Modeling) at Polytech Nice Sophia, Université Côte d'Azur. The course is a one-week project, from June 8 to June 12, 2026, taught by Mahmoud Elsawy and Jean-Luc Bouchot (Inria). Students work in groups of three on scripts to complete, and deliver a 5-page report, a short talk and their code.

The scripts started from the templates of the course repository [pns-mam/ml-intro](https://github.com/pns-mam/ml-intro) (MIT License): the `### STUDENT IMPLEMENTATION ###` markers in the code delimit the parts written by the group.

## 🐶 Dataset

`SmallDB/` is a subset of the [Stanford Dogs dataset](http://vision.stanford.edu/aditya86/ImageNetDogs/) (Khosla et al., 2011), itself built from ImageNet. It contains 1,002 photos of six breeds, each with a Pascal VOC XML file giving the bounding box of the dog:

| Breed | Images |
| --- | --- |
| Chihuahua | 152 |
| basset | 175 |
| Kerry blue terrier | 179 |
| groenendael | 150 |
| malinois | 150 |
| chow | 196 |

The classes are balanced: the Shannon entropy of the distribution is 1.786, against a maximum of ln 6 = 1.792 for perfectly equal classes. The accuracy is therefore a fair metric, and the train/test split (75 % / 25 %) is stratified: the cosine similarity between the class distributions of the two sets is 0.99995.

The dataset is committed in the repository so that the pipeline runs from a fresh clone, in the CI included. The images keep the terms of Stanford Dogs and ImageNet (non-commercial research and educational use).

## 🎯 Goals

1. Build a complete classification pipeline: data loading and exploration, preprocessing, feature extraction, classification and evaluation.
2. Understand why each step matters: the balance of the classes, the padding strategy, the standardization of the features, the bias-variance trade-off, data leakage and the stratification of the split.
3. Compare the classical features (PCA and HOG) with the features learned by a pre-trained convolutional network, and explain the gap.

## 🧭 Principle

```text
SmallDB photos + XML bounding boxes
        ↓ crop, resize to 64x64 with padding
   grayscale images (4,096 pixels)
        ↓                      ↓
  PCA per class              HOG (4x4 cells, 8 bins)
        ↘                      ↙
        concatenated features (30 + 128)
                  ↓ StandardScaler
           kNN  ·  SVM (linear, RBF)        →  about 45 % to 60 %
```

```text
SmallDB photos + XML bounding boxes
        ↓ crop, resize to 224x224 (color)
   VGG16 convolutional layers (frozen, ImageNet weights)
        ↓ global average pooling
   dense 256 + dropout 0.5 + softmax (trained)   →  98 %
```

## 👥 Team

| Member | Talk |
| --- | --- |
| Evrard Lecureur | data, cropping and resizing |
| Romain Ben | PCA, HOG and kNN |
| Zouhair Saitout | SVM, limits and transfer learning |

The code, the report and the slides were written together.

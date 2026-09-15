# How it works

The classical pipeline is split in two scripts. `src/preprocessing_knn.py` loads the dataset, preprocesses the images, extracts the features, runs the kNN analysis and caches the data matrices. `src/svm_grid_search.py` reuses these matrices in a scikit-learn pipeline with an SVM. `src/transfer_learning.py` is independent from them.

## 1. Loading and cropping

Each photo comes with a Pascal VOC XML file. `extract_bounding_box` reads its `xmin`, `ymin`, `xmax` and `ymax`, and `read_and_crop` keeps only that region. Most of the background (grass, furniture, people) disappears before any computation.

## 2. Resizing without distortion

The classifiers need images of the same size, $64 \times 64$ pixels. Resizing a crop directly would squash or stretch the dog, so `resize_and_pad` scales it by

$$r = \min\left(\frac{H_\text{target}}{h}, \frac{W_\text{target}}{w}\right)$$

and centers the result on the canvas. The empty borders are then filled by one of six strategies:

| Padding | Fill |
| --- | --- |
| `white`, `black` | a constant, 1.0 or 0.0 |
| `continuous` | the nearest border pixel (`numpy.pad` in `edge` mode) |
| `reflect` | a mirror of the image |
| `random` | random pixels |
| `propagated_blur` | the `continuous` padding, then a Gaussian blur applied only to the padded area |

A constant padding creates a sharp transition at the border of the crop. The Sobel filters of the HOG descriptor see it as a strong edge, which pollutes the features. The pipeline uses the **propagated blur**, which smooths that transition.

## 3. PCA

A $64 \times 64$ grayscale image is a vector of 4,096 values. A PCA fitted on the training images gives:

* the **scree plot**: the variance explained by each component and its cumulative sum, with the 90 % threshold;
* the **2D projection** of the whole dataset on the first two components, one color per breed: the breeds overlap completely, which announces a hard problem for any classifier;
* the **reconstruction** of an image from its first $k$ components,

$$\hat{x}_k = \bar{x} + \sum_{i=1}^{k} \langle x - \bar{x}, u_i \rangle\, u_i,$$

with the $L_2$ error $\lVert x - \hat{x}_k \rVert$: blurry for $k = 10$, sharp again as $k$ grows.

For the classification, the pipeline does not use the global PCA. It fits **one PCA per class** on the training images of that class and projects every image on the first 5 components of each of the six models: 30 features that describe how well an image fits the subspace of each breed.

## 4. HOG

The Histogram of Oriented Gradients is written by hand in `compute_hog`:

1. Sobel filters give the horizontal and vertical gradients $g_x$ and $g_y$, the magnitude $\sqrt{g_x^2 + g_y^2}$ and the orientation $\arctan2(g_y, g_x)$ brought back to $[0, \pi)$.
2. The image is divided into a $4 \times 4$ grid of cells.
3. In each cell, the magnitudes are accumulated in 8 orientation bins of width $\pi / 8$.

The result is a vector of $4 \times 4 \times 8 = 128$ values describing the local contours, which the PCA (global intensity patterns) does not capture. The two are concatenated: 158 features per image.

## 5. kNN

The features are standardized with a `StandardScaler` before the kNN, because the PCA coordinates and the HOG values have very different magnitudes and the kNN relies on Euclidean distances. The analysis of the script shows:

* the **effect of the scaler**: the test error drops once the features are standardized;
* the **bias-variance trade-off** against $k$: at $k = 1$ the training error is zero (each image is its own nearest neighbor), then the decision boundary smooths and the training error rises while the test error goes through a minimum;
* the **ablation** of the features: PCA only, HOG only and both, the combination being the best.

The reference model is $k = 5$ with the standardized PCA + HOG features. Its confusion matrix shows that it over-predicts the Kerry blue terrier and the chow and under-predicts the Chihuahua and the groenendael.

## 6. SVM

The second script wraps the features in scikit-learn transformers, `PCAInfoPreprocessing` (one PCA per class, fitted in `fit` and applied in `transform`) and `EdgeInfoPreprocessing` (HOG), joined by a `FeatureUnion` inside a `Pipeline`:

```text
MinMaxScaler → FeatureUnion(PCA per class, HOG) → StandardScaler → SVC
```

Fitting the PCA inside the pipeline guarantees that the test images never influence the features, which avoids data leakage during the cross-validation. A `GridSearchCV` with 3 folds tunes the number of components per class (3, 5, 10), the regularization $C$ (1, 5, 10, 20) and the width $\gamma$ of the RBF kernel (0.002 to 0.1). A support vector machine is a binary classifier, so the script compares the **one-versus-one** strategy (one SVM per pair of breeds, 15 models) and the **one-versus-rest** strategy (one SVM per breed against all the others, 6 models), each with a linear and with the tuned RBF kernel.

## 7. Transfer learning

The third script loads the crops in color, resizes them to $224 \times 224$ with the continuous padding and applies the preprocessing of VGG16. The convolutional layers of **VGG16**, pre-trained on ImageNet, are frozen and used as a feature extractor. A small head is trained on top for 8 epochs with Adam:

```text
VGG16 (frozen) → GlobalAveragePooling2D → Dense(256, relu) → Dropout(0.5) → Dense(6, softmax)
```

The six breeds are among the 1,000 classes of ImageNet, which helps VGG16: its features already separate them. Setting `ARCHITECTURE = "xception"` in the script switches to Xception with $299 \times 299$ inputs.

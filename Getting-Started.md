# Getting started

## 📦 Installation

Requires Python 3.12. The dataset is included in the repository (about 84 MB).

```bash
git clone https://github.com/BnRomain/dog-breed-classification.git
cd dog-breed-classification
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt    # add requirements-dev.txt for the tests, Ruff and the slides
```

## ▶️ Running the classical pipeline

```bash
python src/preprocessing_knn.py    # about 30 s
python src/svm_grid_search.py      # about 2 min (grid search of 60 configurations with 3 folds)
```

The first script writes the figures to `docs/figures/` and caches the data matrices and the labels in `cache/` (`.npy` files, ignored by Git). The second script needs that cache and adds the SVM confusion matrix. Their console output gives the entropy of the dataset, the kNN errors (reference, without scaler, ablation), the cosine similarity of the split, the best parameters of the grid search and the four SVM scores.

Two more scripts regenerate the figures of the report that are not produced by the pipeline itself:

```bash
python scripts/make_class_balance.py       # class balance bar plot
python scripts/make_pca_reconstruction.py  # PCA reconstruction with 256x256 images
```

## 🧠 Running the transfer learning

```bash
pip install tensorflow
python src/transfer_learning.py
```

TensorFlow downloads the ImageNet weights of VGG16 (about 60 MB) on first run. Training the head for 8 epochs takes a few minutes on a GPU and tens of minutes on a CPU. The confusion matrix is written to `docs/figures/confusion_matrix_vgg16.png`. Set `ARCHITECTURE = "xception"` at the top of the script to try Xception instead.

## 🧪 Tests and lint

```bash
python -m pytest -v                # 24 tests, coverage report on src/preprocessing_knn.py
ruff check .
ruff format --check .
```

The tests build a tiny dataset with the SmallDB layout in a temporary folder to exercise the loading and cropping functions, and check the padding, the PCA projection, the HOG (sum of the magnitudes, orientation of a vertical edge) and the figure functions.

## 📄 Report and slides

The report is written in LaTeX, with the figures of `docs/figures/`:

```bash
cd docs
latexmk -pdf report-fr.tex         # or pdflatex report-fr.tex, twice
```

The slides are generated with python-pptx from the same figures:

```bash
python scripts/build_slides.py     # writes docs/slides-fr.pptx
```

The talk script, slide by slide with the answers prepared for the jury, is [`docs/talk-script-fr.md`](https://github.com/BnRomain/dog-breed-classification/blob/main/docs/talk-script-fr.md).

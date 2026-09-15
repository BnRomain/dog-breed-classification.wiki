# Dog Breed Classification

Welcome to the wiki of **Dog Breed Classification**, a one-week Machine Learning project of the MAM3 year at Polytech Nice Sophia (June 2026).

The project recognizes the breed of a dog from a photo, among six breeds of the Stanford Dogs dataset, and compares two approaches on the same data: a classical pipeline built from scratch (cropping, resizing, PCA and HOG features, kNN and SVM classifiers) and transfer learning with a frozen VGG16 network.

**[Repository](https://github.com/BnRomain/dog-breed-classification)** · **[Report (French)](https://github.com/BnRomain/dog-breed-classification/blob/main/docs/report-fr.pdf)**

## 🎯 In one sentence

The classical pipeline plateaus around 60 % of test accuracy whatever the classifier or its tuning, transfer learning reaches 98 %: the features set the ceiling, not the classifier.

## 🛠️ Technologies

* **Python 3.12**, **NumPy**, **scikit-learn** (PCA, kNN, SVM, `Pipeline`, `FeatureUnion`, `GridSearchCV`) and **scikit-image** (image loading, resizing, Sobel filters)
* **TensorFlow / Keras** for the transfer learning (VGG16, Xception)
* **Matplotlib** for the figures, **LaTeX** for the report, **python-pptx** for the slides
* **pytest**, **Ruff**, **GitHub Actions**, **Dependabot** and **CodeQL** for the quality and the automation of the repository

## 📖 Wiki pages

* **[Project overview](Project-Overview)**: context, dataset, goals and team.
* **[How it works](How-It-Works)**: every step of the classical pipeline and of the transfer learning, with the formulas.
* **[Results](Results)**: the numbers, the figures and what they mean.
* **[Getting started](Getting-Started)**: run the scripts, the tests and rebuild the report and the slides.
* **[CI/CD & automation](CI-CD-and-Automation)**: GitHub Actions, Dependabot, CodeQL, security and community standards.

## 👥 Team

Romain Ben, Zouhair Saitout and Evrard Lecureur, supervised by Mahmoud Elsawy and Jean-Luc Bouchot (Inria).

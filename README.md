<div align="center">

# Machine Learning Notes

### A continuously growing, hands-on knowledge base for Machine Learning with Python

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![scikit--learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Status](https://img.shields.io/badge/Status-Actively%20Maintained-2ea44f)](#learning-progress)
[![Language](https://img.shields.io/badge/Notes-Persian%20%7C%20English-7A5AF8)](#-about-this-repository)

**Personal learning repository · Course notes · Practical implementations · Experiments**

</div>

---

## About This Repository

This repository is my personal, continuously evolving knowledge base for **Machine Learning with Python**. It documents the concepts I study, the notes I take, the code I write, and the experiments I run while developing my understanding of machine learning.

The repository is designed to grow over time. New topics, notebooks, implementations, comparisons, and practical findings will be added as I progress through Machine Learning and later move toward Deep Learning.

> **Important:** This is a personal set of learning notes, not an official course handout, a complete textbook, or a claim that every listed topic has already been completed. The repository distinguishes current material from topics planned for future study.

### Main goals

- Build a structured and searchable reference for Machine Learning concepts.
- Connect theoretical explanations with Python implementations.
- Keep related topics linked across notebooks for easier navigation.
- Record experiments, observations, evaluation results, and lessons learned.
- Maintain a public record of continuous technical development.
- Extend the foundation toward Deep Learning and applied AI topics.

## Learning Background

These notes are being developed alongside my study of **Machine Learning with Python** at **Tehran Technical Complex (Saadat Abad Branch)**. The material reflects my own class notes, additional study, code experiments, and later corrections.

The published course descriptions from Tehran Technical Complex provide an official topic outline for both Machine Learning with Python and Deep Learning with Python. I used those outlines to shape the long-term roadmap below, while keeping the repository's actual progress separate from the courses' full published scope. The notes in this repository remain my own learning material and are not an official reproduction of the institute's course content.

### Published Machine Learning course outline

The institute's published Machine Learning syllabus includes the following areas and subtopics:

1. **Review of Data Analysis and Mathematics**
   - Linear algebra fundamentals
   - Data analysis review
   - Overview of AI topics covered in the course
2. **Dataset Preparation**
   - Common challenges in preparing datasets
   - K-Fold and separating data for model training and evaluation
3. **Classification**
   - Binary classification
   - Multiclass classification
   - Multilabel classification
   - Multiclass-multilabel classification
   - Classification model evaluation
4. **K-Nearest Neighbors**
   - KNN imputation for preprocessing
   - KNN classification
   - Advantages and limitations
5. **Linear and Logistic Regression**
   - Mathematical implementation of linear regression
   - Gradients and loss functions
   - Common regression loss functions
   - Gradient variants and manual model training
   - Polynomial regression
   - Underfitting and overfitting
   - Early stopping and regularization
   - Logistic regression and Softmax
6. **Support Vector Machines**
   - SVM for classification
   - Support Vector Regression (SVR)
   - Advantages and limitations
7. **Decision Trees**
   - Decision-tree classification and traversal
   - Entropy, split points and Gini impurity
   - Decision-tree regression
8. **Clustering**
   - Unsupervised learning approaches
   - K-Means: operation, evaluation, challenges and variants
   - DBSCAN: operation and evaluation
9. **Dimensionality Reduction**
   - Why dimensionality reduction is useful
   - Projection-based methods, including PCA
   - Manifold-based methods, including LLE
10. **Ensemble Methods**
    - Random Forest
    - Adaptive Boosting (AdaBoost)
    - Advantages and limitations
11. **Neural Networks – Introductory**
    - TensorFlow fundamentals and variables
    - Computational graphs and sessions (as described in the published syllabus)
    - Classification and linear-regression examples
    - Saving and loading models
    - TensorBoard visualization
    - Neuron structure, activation functions and backpropagation
    - Implementing neural-network structures with NumPy
12. **Neural Networks – Advanced**
    - Keras fundamentals
    - Neural-network classification and regression
    - Model visualization, saving, loading and evaluation

**Published prerequisites:** mathematics, statistics and probability; Python programming; and data analysis.

Official syllabus: [Machine Learning with Python – Tehran Technical Complex](https://mftplus.com/machinlearning). Course information: [Machine Learning with Python](https://mftplus.com/lesson?amp%3Brefp=%D8%B3%D8%B9%D8%A7%D8%AF%D8%AA-%D8%A2%D8%A8%D8%A7%D8%AF-%28%D9%85%D8%B1%DA%A9%D8%B2%DB%8C%29&refid=64d252e032a6f71b1f4982b0).

### Published Deep Learning course outline

The institute's published Deep Learning syllabus includes:

1. **Review of Machine Learning and Neural Networks**
   - Activation functions
   - Gradient calculation and loss functions
   - Backpropagation workflow
   - Classification and regression workflows
   - Neural-network training with TensorFlow and Keras
2. **Optimization for Neural-Network Training**
   - Random Search for weight updates
   - Gradient Descent, Mini-batch Gradient Descent and Stochastic Gradient Descent
   - Moving averages, Momentum and Nesterov Momentum
   - AdaGrad, RMSProp and Adam
3. **Deep Neural-Network Fundamentals**
   - Data preprocessing and PCA
   - Weight initialization: Random, Xavier and He
   - Batch Normalization
   - Hyperparameter optimization and learning-rate adjustment
   - Monitoring and visualizing accuracy and loss
   - L1/L2 regularization and Dropout
   - Data Augmentation
4. **Convolutional Neural Networks (CNNs)**
   - Fully Connected, Convolutional, Pooling and Softmax layers
   - Dimensions, stride and padding
   - AlexNet, VGG, GoogLeNet and ResNet architectures
   - CNN implementation with Keras and PyTorch
5. **Transfer Learning**
   - Transfer-learning concepts and their use in CNNs
6. **Recurrent Neural Networks (RNNs)**
   - Recurrent cells and architectures
   - Vanishing and exploding gradients
   - LSTM, GRU and bidirectional RNNs
7. **Sequence-to-Sequence (Seq2Seq)**
8. **Transformers**
   - Attention layers
   - BERT
9. **Variational Autoencoders (VAEs)**
   - Supervised and unsupervised learning context
   - Generative models and Autoencoders
   - Variational Autoencoders
10. **Generative Adversarial Networks (GANs)**
    - Deep Convolutional GANs (DCGANs)
    - Semi-Supervised GANs
    - Conditional GANs
    - CycleGANs

**Published prerequisites:** mathematics and statistics, Python programming, data analysis, and Machine Learning.

Official syllabus: [Deep Learning with Python – Tehran Technical Complex](https://mftplus.com/deeplearning). Course information: [Deep Learning with Python](https://mftplus.com/lesson?amp%3Brefp=%D8%B3%D8%B9%D8%A7%D8%AF%D8%AA-%D8%A2%D8%A8%D8%A7%D8%AF-%28%D9%85%D8%B1%DA%A9%D8%B2%DB%8C%29&refid=64e32b2c32a6f7ac9c374e55).

These outlines describe the institute's published course scope. The checked items in this repository indicate only the notes currently present here; they do not imply that the full course has been completed.
---

## Repository Structure

```text
Machine-Learning-Notes/
│
├── machine_learning_fundamentals/
│   ├── notebooks/
│   │   ├── 01_introduction.ipynb
│   │   ├── 02_types_of_learning.ipynb
│   │   ├── 03_learning_mechanisms.ipynb
│   │   ├── 04_libraries_and_solvers.ipynb
│   │   └── 05_learning_mechanism.ipynb
│   └── images/
│
├── data_preprocessing/
│   └── imputation.ipynb
│
├── data_splitting/
│   ├── train_test_split.ipynb
│   └── stratified_shuffle_split.ipynb
│
├── model_evaluation/
│   └── classification_metrics.ipynb
│
├── supervised_learning/
│   └── classification/
│       ├── similarity_distance.ipynb
│       └── instance_based/
│           └── knn/
│               ├── knn.ipynb
│               ├── utils.ipynb
│               └── find_outlier_knn.ipynb
│
├── images/
├── .gitignore
└── README.md
```

The structure is organized by subject area so that new notebooks can be added without having to redesign the repository. The `images/` directories contain figures referenced by the notebooks; keep those relative paths intact when moving or renaming files.

## Table of Contents

- [Machine Learning Fundamentals](#machine-learning-fundamentals)
- [Data Preprocessing](#data-preprocessing)
- [Data Splitting](#data-splitting)
- [Model Evaluation](#model-evaluation)
- [Supervised Learning](#supervised-learning)
- [K-Nearest Neighbors](#k-nearest-neighbors-knn)
- [Learning Progress](#learning-progress)
- [Tools and Technologies](#tools-and-technologies)
- [How to Use the Notebooks](#how-to-use-the-notebooks)
- [Reproducibility and Good Practices](#reproducibility-and-good-practices)
- [Planned Topics](#planned-topics)
- [Repository Maintenance](#repository-maintenance)
- [Contact](#contact)

---

## Machine Learning Fundamentals

This section introduces the core ideas and terminology used throughout the repository.

| Topic | What it covers | Notes |
|---|---|---|
| Introduction to Machine Learning | AI, ML, DL, explicit and implicit programming, prerequisites | [Open notebook](machine_learning_fundamentals/notebooks/01_introduction.ipynb) |
| Types of Learning | Supervised, Unsupervised, Semi-Supervised, Reinforcement and Self-Supervised Learning | [Open notebook](machine_learning_fundamentals/notebooks/02_types_of_learning.ipynb) |
| Learning Mechanisms | Iterative optimization, statistical methods, instance-based learning, trees and ensembles | [Open notebook](machine_learning_fundamentals/notebooks/03_learning_mechanisms.ipynb) |
| Libraries and Solvers | ML/DL libraries, Estimators, Parameters, Hyperparameters, Solvers and Optimizers | [Open notebook](machine_learning_fundamentals/notebooks/04_libraries_and_solvers.ipynb) |
| Learning Mechanism Summary | Model categories, optimization approaches, batch/online learning, eager/lazy learning | [Open notebook](machine_learning_fundamentals/notebooks/05_learning_mechanism.ipynb) |

## Data Preprocessing

Preparing data is a critical part of a machine learning workflow. The notes in this section will be expanded as additional preprocessing techniques are studied.

| Topic | What it covers | Notes |
|---|---|---|
| Imputation | Replacing missing values using imputation techniques | [Open notebook](data_preprocessing/imputation.ipynb) |

### Planned extensions

- Missing-value analysis and imputation strategies
- Categorical feature encoding
- Feature scaling and normalization
- Outlier detection and treatment
- Feature transformation and feature engineering
- Data leakage prevention in preprocessing pipelines

## Data Splitting

A reliable evaluation requires separating the data used to train a model from the data used to evaluate it.

| Topic | What it covers | Notes |
|---|---|---|
| Train/Test Split | Training and test sets, random splitting, time-series considerations, stratification and data leakage | [Open notebook](data_splitting/train_test_split.ipynb) |
| Stratified Shuffle Split | Repeated stratified train/test partitions | [Open notebook](data_splitting/stratified_shuffle_split.ipynb) |

### Key principles

- Fit preprocessing transformations on training data only; apply the fitted transformation to validation and test data.
- Use stratification when appropriate for classification tasks, especially when preserving class proportions matters.
- Do not randomly shuffle time-dependent observations when temporal order is part of the problem.
- Keep the final test set separate from model selection and hyperparameter tuning.
- For robust model selection, use a validation set or cross-validation where appropriate.

## Model Evaluation

Model evaluation should reflect the actual objective and the cost of different prediction errors.

| Topic | What it covers | Notes |
|---|---|---|
| Classification Metrics | Confusion matrix, Accuracy, Precision, Recall, F1-score, support and class imbalance | [Open notebook](model_evaluation/classification_metrics.ipynb) |

### Topics to expand

- Confusion matrix interpretation
- Binary and multiclass classification metrics
- Macro, micro and weighted averaging
- Balanced accuracy
- ROC curve and AUC
- Precision–Recall curve
- Regression metrics: MAE, MSE, RMSE and R²
- Cross-validation and model selection
- Validation strategy and threshold selection

## Supervised Learning

Supervised learning uses labeled examples to learn a mapping from input features to a target variable.

### Classification foundations

| Topic | What it covers | Notes |
|---|---|---|
| Distance and Similarity | Coordinate spaces, Euclidean and Manhattan distance, cosine similarity, binary similarity measures | [Open notebook](supervised_learning/classification/similarity_distance.ipynb) |

### Instance-Based Learning

Instance-based methods retain training examples and use them directly when making predictions for new observations.

#### K-Nearest Neighbors (KNN)

| Notebook | Focus |
|---|---|
| [KNN](supervised_learning/classification/instance_based/knn/knn.ipynb) | KNN classification workflow, model construction, input shapes, hyperparameters and evaluation |
| [Nearest Neighbors Utilities](supervised_learning/classification/instance_based/knn/utils.ipynb) | `NearestNeighbors` and `KNNImputer` |
| [Outlier Detection with LOF](supervised_learning/classification/instance_based/knn/find_outlier_knn.ipynb) | Local Outlier Factor and comparison with statistical/IQR approaches |

### KNN concepts covered

- Instance-based and distance-based learning
- Choosing the number of neighbors (`n_neighbors`)
- Euclidean and Manhattan distance
- Distance-based weighting
- Feature scaling and its effect on distance calculations
- Train/test separation and class stratification
- Classification metrics and `classification_report`
- Input array shape: `(n_samples, n_features)`
- Nearest-neighbor search utilities
- KNN-based imputation
- Local Outlier Factor (LOF)

### Planned supervised-learning algorithms

The following are planned areas for future notes and implementations. Their presence here does not mean they have already been studied or implemented:

- Linear Regression
- Logistic Regression
- Decision Trees
- Random Forests and other Ensemble methods
- Support Vector Machines (SVM)
- Naive Bayes
- Gradient Boosting methods
- Additional classification and regression workflows

## Learning Progress

The checklist below reflects the material currently represented in the repository. It will be updated as new notes and implementations are added.

- [x] Introduction to Machine Learning
- [x] Types of Machine Learning
- [x] Learning Mechanisms
- [x] ML Libraries, Estimators, Parameters and Hyperparameters
- [x] Train/Test Split fundamentals
- [x] Stratified Shuffle Split notebook
- [x] Classification evaluation metrics
- [x] Distance and similarity measures
- [x] K-Nearest Neighbors fundamentals and implementation notes
- [x] Nearest-neighbor utilities
- [x] KNN imputation notes
- [x] Local Outlier Factor notes
- [ ] Complete preprocessing reference
- [ ] Validation strategies and cross-validation
- [ ] Additional supervised-learning algorithms
- [ ] Unsupervised-learning implementations
- [ ] Model selection and hyperparameter optimization
- [ ] End-to-end machine learning workflows

A checked item means that a notebook or notes currently exist in this repository; it does not imply that the topic is exhaustive or mastered.

## Tools and Technologies

The repository currently uses or discusses the following tools and technologies:

| Tool / Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Interactive notes, experiments and code cells |
| NumPy | Numerical operations and array manipulation |
| pandas | Tabular data manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| scikit-learn | Machine learning estimators, preprocessing, neighbors and metrics |
| SciPy | Scientific computing and distance functions |

Additional frameworks such as TensorFlow, PyTorch and Keras may be introduced in the Deep Learning phase.

## How to Use the Notebooks

### Option 1: Run locally

1. Install Python 3.
2. Create and activate a virtual environment.
3. Install the libraries required by the notebook you want to run.
4. Install Jupyter Notebook or JupyterLab.
5. Open the repository and run the notebook cells in order.

Example setup:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Install common packages:

```bash
python -m pip install --upgrade pip
python -m pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter
```

Launch Jupyter:

```bash
jupyter lab
```

> Package requirements may vary by notebook. The commands above install a general working environment, not a guarantee that every future notebook will use only these packages.

### Option 2: View on GitHub

GitHub can render `.ipynb` notebooks directly in the browser. Open a notebook from the repository tree to read its Markdown explanations, code and saved outputs. To execute cells, use a local Jupyter environment or another compatible notebook platform.

## Reproducibility and Good Practices

As the repository grows, the following practices will be applied consistently:

- Keep explanations and code in logically separated notebook cells.
- Use descriptive notebook and variable names.
- Prefer relative links between notebooks and repository assets.
- Keep source code unchanged when making editorial-only corrections to notes.
- Record dataset sources and licenses whenever external datasets are added.
- Avoid committing private data, credentials, local configuration, virtual environments or large generated artifacts.
- Use fixed random seeds when reproducible experiments are required.
- Separate training, validation and test data according to the evaluation design.
- Fit preprocessing steps only on training data to prevent data leakage.
- Record model settings, metrics and relevant observations for experiments.
- Update this README when a new major topic or directory is introduced.

## Planned Topics

This repository will gradually expand beyond the current notes. The roadmap below is a long-term learning map, not a claim that the material is already present.

### Machine Learning foundations

- Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- Feature engineering and feature selection
- Regression and classification algorithms
- Clustering and dimensionality reduction
- Model evaluation and selection
- Hyperparameter tuning
- Imbalanced learning
- End-to-end pipelines
- Model persistence and inference

### Deep Learning foundations

The future Deep Learning section will follow the published course topics and expand them with the mathematical and implementation foundations needed to understand neural networks:

- Artificial Neural Networks (ANNs) and deep network fundamentals
- Tensors and tensor operations
- Neural network layers and activation functions
- Loss functions and gradient-based optimization
- Weight initialization
- Gradient Descent and backpropagation
- Training loops, epochs and mini-batches
- Overfitting, regularization and data augmentation
- TensorFlow, PyTorch and Keras

### Applied Deep Learning

- Convolutional Neural Networks (CNNs)
- Transfer Learning
- Recurrent Neural Networks (RNNs)
- Sequence-to-Sequence (Seq2Seq) architectures
- Transformers
- Variational Autoencoders (VAEs)
- Generative Adversarial Networks (GANs)
- Computer Vision and image understanding
- Natural Language Processing (NLP)
- Model evaluation, deployment and practical workflows

This roadmap is aligned with the published Deep Learning with Python course outline from Tehran Technical Complex, with additional foundational topics included to make the learning path coherent. Actual progress will be tracked separately.

## Repository Maintenance

This is a living repository. When adding a new topic:

1. Place the notebook in the most relevant subject directory.
2. Give the notebook a clear, descriptive filename.
3. Add a link to it in the relevant README section.
4. Update the learning-progress checklist if appropriate.
5. Check all relative image and notebook links.
6. Keep temporary files, local IDE settings and unrelated project folders out of the repository.

### Suggested commit message style

Use short, descriptive commit messages. Examples:

```text
docs: add notes on feature scaling
feat: add KNN classification experiment
docs: improve train-test split explanations
fix: repair notebook navigation links
refactor: reorganize supervised learning notes
```

Suggested prefixes:

- `docs`: documentation or note changes
- `feat`: a new notebook, topic or experiment
- `fix`: correction of broken links or errors
- `refactor`: organization changes without changing the underlying code behavior
- `chore`: repository maintenance

## Contact

**Mahdi Shahsavany**

- **LinkedIn:** [linkedin.com/in/mahdishahsavany](https://www.linkedin.com/in/mahdishahsavany/)
- **GitHub:** [github.com/Mahdishahsavany](https://github.com/Mahdishahsavany)
- **Email:** [Mahdishahsavany@gmail.com](mailto:Mahdishahsavany@gmail.com)

---

<div align="center">

**Learning continuously. Building practically. Improving one experiment at a time.**

</div>

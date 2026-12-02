# AIML Lab — DTU CSE

This repository is a collection of academic lab work and supporting material for Artificial Intelligence and Machine Learning (AIML). It contains Jupyter notebooks, selected PDF experiment write-ups, and datasets used by the experiments.

> **Repository type:** coursework / lab archive. The notebooks are useful as learning references; they should not be presented as production-ready applications without further engineering, testing, documentation, and deployment work.

## Experiment index

| Topic | Repository path | Contents visible in this repository |
|---|---|---|
| Artificial Neural Network (ANN) | [ANN/](./ANN/) | Neural network and backpropagation from scratch notebook; experiment PDF |
| Decision Tree | [Decision Tree/](<./Decision%20Tree/>) | Decision tree experiment notebook |
| Exploratory Data Analysis | [EDA/](./EDA/) | EDA notebook; Iris and cleaned flags datasets |
| K-Means | [K-Means/](<./K-Means/>) | K-Means clustering notebook; Mall Customers dataset; PDF write-up |
| K-Nearest Neighbours (KNN) | [KNN/](./KNN/) | KNN assignment notebook |
| Linear Regression | [Linear_Regression/](./Linear_Regression/) | Linear regression notebook; California housing train/test data |
| Logistic Regression | [Logistic_Regression/](./Logistic_Regression/) | Logistic regression notebook; spam dataset |
| Markov Decision Process (MDP) | [MDP/](./MDP/) | MDP notebook; experiment PDF |
| Naive Bayes | [Naive_Bayes/](./Naive_Bayes/) | Naive Bayes notebook; spam dataset; confusion-matrix / vectorizer images |
| Support Vector Machine (SVM) | [SVM/](./SVM/) | SVM and kernel-trick notebook; experiment PDF |

## Working with the notebooks

1. Clone the repository.
2. Open the required `.ipynb` file in JupyterLab, Jupyter Notebook, or VS Code.
3. Check the notebook's data-loading paths before running it. Some notebooks expect the dataset files to remain in their experiment folders.
4. Install the Python packages imported by the notebook if they are not already available in your environment.

The repository does not currently provide a consolidated, pinned Python dependency file. Package requirements should be recorded per experiment before treating the notebooks as reproducible portfolio demonstrations.

## Suggested next improvements

- Add a small, experiment-specific README with the objective, dataset source, setup, and result interpretation.
- Restart and run each notebook from a clean kernel; remove stale outputs and fix any broken paths.
- Add a `requirements.txt` or environment file for each experiment after verifying the imports.
- Separate original datasets from generated outputs and document dataset provenance.
- Select one experiment for a standalone, tested application if it is to be showcased for software engineering roles.

## Scope

This index describes the files currently organised in the repository. It does not claim that every notebook has been freshly executed or independently validated.

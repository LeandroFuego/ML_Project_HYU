# ML-HYU-CC-Fraud-Detection
# Credit Card Fraud Detection: Autoencoder vs XGBoost

This project focuses on detecting fraudulent credit card transactions using two distinct machine learning approaches: Autoencoders for unsupervised anomaly detection and XGBoost for supervised classification.

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Setup and Installation](#setup-and-installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Results and Findings](#results-and-findings)
- [Technologies Used](#technologies-used)
- [License](#license)

## Project Overview

Credit card fraud is a significant problem in the financial industry. This project aims to build and compare the performance of two machine learning models in identifying fraudulent transactions from a given dataset. The primary goal is to develop robust models that can accurately distinguish between legitimate and fraudulent activities.

## Features

- **Data Preprocessing:** Handling of imbalanced datasets, feature scaling, and data splitting.
- **Autoencoder Model:** Implementation of a deep learning autoencoder for anomaly detection, leveraging its ability to learn normal patterns and flag deviations.
- **XGBoost Model:** Development of a gradient boosting model for supervised classification, known for its high performance on tabular data.
- **Model Evaluation:** Comprehensive evaluation of both models using appropriate metrics (e.g., Precision, Recall, F1-Score, AUC-PR) relevant for imbalanced classification tasks.
- **Comparative Analysis:** A detailed comparison of Autoencoder and XGBoost performance, highlighting their strengths and weaknesses in the context of fraud detection.

## Setup and Installation

To get a copy of the project up and running on your local machine, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/your-repository-name.git
    cd your-repository-name
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scripts\activate`
    ```

3.  **Install the required packages:**
    ```bash
    pip install -r requirements.txt
    ```

## Usage

To run the analysis and reproduce the results, execute the Jupyter Notebook:

1.  **Start Jupyter Lab/Notebook:**
    ```bash
    jupyter lab
    # or jupyter notebook
    ```

2.  **Navigate to the `notebooks/` directory** and open `CreditCard_1.ipynb`.

3.  **Run all cells** in the notebook to see the data preprocessing, model training, evaluation, and comparison.

## Project Structure

```
.gitignore
LICENSE
README.md
requirements.txt
notebooks/
├── CreditCard_1.ipynb
└── # Add any other notebooks here
```

## Results and Findings

*(To be filled by the user: Briefly summarize the key findings, model performance, and conclusions from your analysis. You can also refer to specific sections or plots in the notebook.)*

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow/Keras (for Autoencoder)
- XGBoost
- Matplotlib
- Seaborn
- Jupyter Notebook

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

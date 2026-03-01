# Aspect-Based Sentiment Analysis (ABSA)

## Overview

This repository contains the source code, dataset, and trained models for an Aspect-Based Sentiment Analysis (ABSA) project using th . The primary objective is to identify specific aspects or features within a given text and classify the sentiment (positive, negative, or neutral) associated with each of those individual aspects.
This project utilizes the **UIT-ViSFD** (Vietnamese Smartphone Feedback Dataset) as a benchmark to handle the complexities of aspect-based sentiment analysis for Vietnamese e-commerce reviews.

## Repository Structure

* **`absa_01.ipynb`**: The core Jupyter Notebook containing the data preprocessing steps, NLP model implementation, training pipeline, and evaluation metrics.
* **`absa_model/`**: This directory is used to store the saved model files, weights, and architectures generated during or after training.
* **`data-01/`**: The directory containing the dataset(s) used for training and evaluating the sentiment analysis model.
* **`report.pdf`**: A detailed project report documenting the methodology, experimental setup, and final results of the analysis.
* **`.gitignore`**: Specifies intentionally untracked files that Git should ignore.

## Prerequisites

To explore and run the code, you will need a Python environment with Jupyter Notebook installed. Depending on the specific libraries used in the notebook, you will likely need standard machine learning and natural language processing packages (such as `pandas`, `numpy`, `scikit-learn`, `nltk`, `transformers`, `torch`, or `tensorflow`).

## Installation & Usage

1. **Clone the repository:**
```bash
git clone https://github.com/vinhhbui/absa-sentiment.git
cd absa-sentiment

```


2. **Launch Jupyter Notebook:**
```bash
jupyter notebook absa_01.ipynb

```


3. **Run the Notebook:**
Execute the cells in `absa_01.ipynb` sequentially. The notebook is configured to load the raw data from the `data-01/` folder, run the sentiment analysis experiments, and output the results or save the final model into the `absa_model/` directory.
4. **Review the Results:**
For a comprehensive understanding of the project's design choices, theoretical background, and performance analysis, please read through `report.pdf`.

## Conclusion

Thank you for checking out this project. If you find this codebase helpful or have ideas for improvements, feel free to contribute and give a star.
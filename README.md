# AI vs. Human Text Classifier

## Overview

A machine learning project designed to classify text as human-written or AI-generated using statistical and structural features.

This project was developed as part of the Big Data Analytics course (IT 1322).

## Project Objectives

- Analyze human-written and AI-generated texts.
- Extract statistical and structural text features.
- Normalize and visualize extracted attributes.
- Train and evaluate classification models.
- Compare model performance using multiple evaluation metrics.

## Dataset

The dataset contains 29,145 text samples.

| Class | Samples | Percentage |
|-------|---------|------------|
| Human-written | 17,508 | 60.07% |
| AI-generated | 11,637 | 39.93% |

The target variable `generated` represents

- `0` — Human-written
- `1` — AI-generated

## Features Extracted

- Number of characters
- Number of words
- Number of sentences
- Average word length
- Standard deviation of word length
- Average sentence length
- Punctuation count
- Uppercase character ratio
- Digit ratio
- Unique word ratio

## Models Used

- Decision Tree
- K-Nearest Neighbors (K-NN)
- Neural Network (MultilayerPerceptron in Weka)

## Results

The models were evaluated using a 66% training and 34% testing split.

| Model | Accuracy | Precision | Recall | F1-score |
|-------|----------|-----------|--------|----------|
| Decision Tree | 91.63% | 89.48% | 89.59% | 89.53% |
| K-NN | 93.23% | 91.85% | 91.13% | 91.49% |
| Neural Network | 93.13% | 94.66% | 87.74% | 91.07% |

Precision, recall, and F1-score refer to the AI-generated class.

## Key Findings

- K-NN achieved the highest accuracy, recall, and F1-score.
- The Neural Network achieved the highest precision.
- Human-written texts were generally longer in this dataset.
- AI-generated texts tended to have longer words and a higher unique word ratio.

These findings apply to the dataset used in this project.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Weka
- Jupyter Notebook / Google Colab

## Repository Structure

```text
AI-vs-Human-Text-Classifier/
├── Code.ipynb
├── Project_Report.docx
└── README.md
```

## Running the Project

1. Open `Code.ipynb` in Google Colab.
2. Upload `AIHumanDataset.csv`.
3. Run the notebook cells in order.
4. Export the training and testing files for Weka.
5. Train the MultilayerPerceptron model in Weka.
6. Enter the resulting confusion matrix counts in the evaluation section.

## Team

- Reema Mohammed
- Rafa Almayouf
- Renad Almuhaysin

## Course

Big Data Analytics — IT 1322

# Product Review Sentiment Analysis using Machine Learning

## Project Overview

This project aims to classify customer product reviews as **Positive or Negative** using Machine Learning.

The model is trained using the Amazon Fine Food Reviews dataset from Kaggle. It uses Natural Language Processing (NLP) techniques to understand review text and predict customer sentiment.

## Objectives

- Load and clean product review data.
- Convert text data into numerical features.
- Split the dataset into training and testing sets.
- Train a Logistic Regression classification model.
- Predict sentiment for new customer reviews.
- Evaluate model performance using Accuracy and F1-score.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Natural Language Processing (NLP)

## Dataset

**Amazon Fine Food Reviews Dataset**

Source: [Kaggle – Amazon Fine Food Reviews](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews)

The dataset contains customer reviews and ratings of food products.

Important columns used:
- `Text` – Customer review
- `Score` – Customer rating

## Methodology

### 1. Data Loading
Loaded the Kaggle dataset using Pandas.

### 2. Data Cleaning
- Removed missing values.
- Removed duplicate reviews.
- Selected the required columns.

### 3. Sentiment Classification

Converted star ratings into sentiment labels:

| Rating | Sentiment |
|---|---|
| 1 and 2 | Negative (0) |
| 3 | Neutral (Removed) |
| 4 and 5 | Positive (1) |

### 4. Feature Extraction

Used **TF-IDF (Term Frequency–Inverse Document Frequency)** to convert review text into numerical features.

### 5. Train-Test Split

Split the dataset into:
- 80% Training Data
- 20% Testing Data

### 6. Model Training

Used **Logistic Regression** from Scikit-learn to train the sentiment classification model.

### 7. Model Evaluation

Evaluated the model using:
- Accuracy Score
- F1-score
- Precision
- Recall

## Project Workflow

1. Import required libraries.
2. Load the dataset.
3. Clean the review text.
4. Create sentiment labels.
5. Extract TF-IDF features.
6. Split the dataset.
7. Train the Logistic Regression model.
8. Predict sentiment.
9. Evaluate model performance.

## How to Run the Project

1. Download the dataset from Kaggle.
2. Open Google Colab.
3. Upload the project notebook.
4. Upload `Reviews.csv` when prompted.
5. Run all the code cells.
6. Test the model using new product reviews.

## Sample Prediction

**Input Review:**
"This product is amazing and I love it."

**Predicted Sentiment:** Positive

**Input Review:**
"Very bad quality. I am disappointed."

**Predicted Sentiment:** Negative

## Results

The model predicts whether a customer review is positive or negative.

Evaluation metrics:
- Accuracy: To be filled in after running the model.
- F1-score: To be filled in after running the model.

## Conclusion

This project demonstrates how Machine Learning and Natural Language Processing can be used to analyze customer opinions from product reviews.

Logistic Regression combined with TF-IDF provides a simple approach to binary sentiment classification.
## Author

Internship Project – Product Review Sentiment Analysi**Tools:** Python, Google Colab, Pandas, NumPy and Scikit-learn

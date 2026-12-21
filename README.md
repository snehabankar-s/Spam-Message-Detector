# Spam Message Detector using Machine Learning

## 1. Project Overview

This project focuses on building a Spam Message Detector using Machine Learning and Natural Language Processing (NLP).

The model classifies SMS messages into two categories:
- **Ham:** Genuine or normal messages.
- **Spam:** Unwanted or promotional messages.

## 2. Dataset

- **Source:** Dataset provided in the Virtualworks Internship Task 2 Project Files.
- **File:** `sms_message.csv`
- **Target column:** `label`
- **Message column:** `message`

Duplicate messages were removed before training the models.

## 3. Technologies and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Regular Expressions (re)

## 4. Project Workflow

1. Load and explore the SMS dataset.
2. Check missing values and class distribution.
3. Remove duplicate messages.
4. Clean text by converting it to lowercase and removing punctuation and extra spaces.
5. Examine common words in Ham and Spam messages.
6. Split the dataset into training and testing sets.
7. Convert text into numerical features using TF-IDF.
8. Train two machine learning models:
   - Multinomial Naive Bayes
   - Logistic Regression
9. Evaluate model performance.
10. Analyse incorrect predictions.
11. Test the prediction function using custom messages.

## 5. Model Performance

The following results were obtained on the test dataset:

| Metric | Naive Bayes | Logistic Regression |
|---|---:|---:|
| Accuracy | 97.75% | 98.62% |
| Spam Precision | 98.59% | 99.31% |
| Spam Recall | 92.72% | 95.36% |
| Spam F1-Score | 95.56% | 97.30% |

Logistic Regression achieved better results across all the reported metrics.

## 6. Why Accuracy Alone Is Not Enough

The dataset contains more Ham messages than Spam messages. Due to this class imbalance, accuracy alone may not provide a complete picture of model performance.

Therefore, Spam precision, recall, and F1-score are also used to evaluate how effectively the model identifies Spam messages.

## 7. Incorrect Prediction Analysis

The Logistic Regression model made 8 incorrect predictions on the test dataset.

Five examples include:

1. **Wi-Fi password message:** Ordinary conversational wording may make classification difficult.
2. **Photo-sharing message:** Common conversational words may not clearly indicate Spam.
3. **Parcel delivery message:** Delivery and payment-related words may resemble Spam patterns.
4. **Free pizza message:** The word "free" may be associated with promotional messages.
5. **Investment message:** Financial and investment-related wording may resemble promotional Spam.

These examples show that a model may struggle to understand context and ambiguous wording.

## 8. Custom Message Testing

The prediction function was tested using three self-written messages.

| Message | Prediction |
|---|---|
| Hey, I will meet you at college tomorrow. | Not Spam |
| Congratulations! You have won a free gift. Claim now! | Spam |
| Please send me the assignment before evening. | Not Spam |

## 9. Conclusion

The Spam Message Detector was successfully developed using TF-IDF and machine learning classification algorithms.

Both Multinomial Naive Bayes and Logistic Regression performed well. Logistic Regression achieved the highest Spam F1-score of 97.30% and was selected as the better-performing model.

This project demonstrates how Natural Language Processing and Machine Learning can be used to identify unwanted SMS messages.

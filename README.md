# sms-spam-detection
day 1-5AI/Ml project
# SMS Spam Detector

## 1. Target
The target of this project is to develop a Machine Learning-based SMS Spam Detector that can automatically identify whether a text message is **Spam** or **Ham (Not Spam)**. It helps users identify unwanted messages and avoid fraudulent or promotional SMS.

## 2. Task
- Collect and load the SMS Spam Collection dataset (`spam.csv`).
- Clean and preprocess SMS text messages using NLP techniques.
- Convert text messages into numerical features using TF-IDF Vectorization.
- Train machine learning models:
  - Multinomial Naive Bayes
  - Linear Support Vector Machine (SVM)
- Evaluate the performance of both models.
- Develop a web application using Streamlit to classify new SMS messages.

## 3. Features
- Automatically detects spam and legitimate SMS messages.
- Uses Natural Language Processing (NLP) for text preprocessing.
- Implements two machine learning algorithms.
- Provides real-time SMS message prediction.
- Simple and user-friendly Streamlit interface.
- Displays prediction results as Spam or Ham.
- Helps users identify suspicious and unwanted messages.

## 4. Measure
The performance of the SMS Spam Detector is measured using the following evaluation metrics:

- **Accuracy:** Measures the overall percentage of correctly classified messages.
- **Precision:** Measures how many messages predicted as spam are actually spam.
- **Recall:** Measures how many actual spam messages are correctly detected.
- **F1-Score:** Measures the balance between precision and recall.
- **Confusion Matrix:** Shows the number of correct and incorrect predictions.

Both Multinomial Naive Bayes and Linear SVM models are evaluated and compared to identify the better-performing model.

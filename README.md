# Fake News Detection Using NLP

## Project Overview

This project focuses on detecting fake and real news articles using Natural Language Processing (NLP) and Machine Learning techniques. It analyzes the textual content of news articles and classifies them as **Fake News** or **Real News** using a Support Vector Machine (SVM) model.

The project uses TF-IDF (Term Frequency–Inverse Document Frequency) for text feature extraction and SVM for classification.

## Objectives

- Analyze and preprocess news article text.
- Convert textual data into numerical features using TF-IDF.
- Train a machine learning model to classify fake and real news.
- Evaluate the model's ability to identify misleading information.
- Save the trained model and vectorizer for future predictions.

## Technologies Used

- Python
- Natural Language Processing (NLP)
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorization
- Support Vector Machine (SVM)
- Jupyter Notebook

## Dataset

**WELFake Dataset**

The project uses the WELFake dataset, which contains real and fake news articles for binary classification.

The dataset includes:
- Title
- Text
- Label (Fake or Real)

Note: The original dataset is not included in this repository because of its large file size.

## Project Workflow

1. Data Loading – Import the WELFake dataset.
2. Data Preprocessing – Clean and prepare the news text for analysis.
3. Feature Extraction – Convert text into numerical representations using TF-IDF.
4. Model Training – Train an SVM classifier using the extracted features.
5. Model Evaluation – Evaluate the classification performance.
6. Model Saving – Save the trained SVM model and TF-IDF vectorizer as pickle files.

## Project Structure

```text
Fake_News_Detection_NLP/
│
├── Madhu_Fake_News_Detector_NLP.ipynb
├── fake_news_svm.pkl
├── fake_news_svm_final.pkl
├── tfidf_vectorizer.pkl
├── tfidf_vectorizer_final.pkl
├── .gitignore
└── README.md
```

## Model Details

**Feature Extraction:** TF-IDF Vectorizer

**Classification Algorithm:** Support Vector Machine (SVM)

The TF-IDF vectorizer converts news articles into numerical feature vectors, which are then passed to the trained SVM model for classification.

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/Madhukunchala99/Fake_News_Detection_NLP.git
```

2. Navigate to the project directory:

```bash
cd Fake_News_Detection_NLP
```

3. Install the required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn nltk jupyter
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook Madhu_Fake_News_Detector_NLP.ipynb
```

5. Run the notebook cells sequentially to explore the preprocessing, feature extraction, model training, and evaluation process.

## Saved Model Files

- `fake_news_svm.pkl` – Saved SVM classification model.
- `fake_news_svm_final.pkl` – Final saved SVM model.
- `tfidf_vectorizer.pkl` – Saved TF-IDF vectorizer.
- `tfidf_vectorizer_final.pkl` – Final saved TF-IDF vectorizer.

## Future Improvements

- Develop a simple web application for real-time fake news detection.
- Experiment with additional machine learning and deep learning algorithms.
- Improve classification performance through hyperparameter tuning.
- Integrate a user-friendly interface for entering news articles and viewing predictions.

## Author

**Madhu Kunchala**

GitHub: [@Madhukunchala99](https://github.com/Madhukunchala99)

---

*This project was developed as a practical implementation of Natural Language Processing and Machine Learning for text classification.*

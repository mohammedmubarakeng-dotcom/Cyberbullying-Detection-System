# 🛡️ Cyberbullying Detection System

An AI-powered content moderation system that detects cyberbullying in social media posts using Machine Learning and Natural Language Processing.

## 📋 Overview

This project implements a complete cyberbullying detection pipeline:
- **Data preprocessing** and text cleaning
- **TF-IDF feature extraction**
- **Logistic Regression classification**
- **Interactive Streamlit dashboard** for real-time analysis
- **Comprehensive visualizations** for model interpretation

## 🎯 Key Features

- ✅ Real-time text analysis
- ✅ Confidence scoring with risk levels
- ✅ Interpretable results (flagged terms)
- ✅ Interactive dashboard with visualizations
- ✅ Model performance metrics
- ✅ Ethical AI considerations

## 📊 Performance Metrics

| Metric | Value |
|--------|-------|
| Accuracy | 81.0% |
| Precision | 96.5% |
| Recall | 80.2% |
| F1-Score | 87.6% |

## 🚀 Quick Start

### Prerequisites
```bash
Python 3.7+
pip install -r requirements.txt

### Installation

1. Clone the repository:
git clone https://github.com/yourusername/cyberbullying-detection.git
cd cyberbullying-detection

2. Install dependencies:
pip install -r requirements.txt

3. Run the analysis:
python src/cyberbullying-analysis.py

4. Launch the dashboard:
streamlit run dashboard/streamlit-dashboard.py


### 🧠 Model Details:

Algorithm: Logistic Regression

Feature Extraction: TF-IDF (5000 features, n-gram range 1-2)

Training Data: 46,828 tweets after preprocessing

Categories: 6 types of cyberbullying + non-bullying

Class Balance: Balanced across categories

### 📈 Visualizations

The project generates comprehensive visualizations including:

Model performance metrics

Confusion matrix

Class distribution

Top cyberbullying indicators

Error analysis breakdown

### 🤝 Ethical Considerations
This system is designed as a flagging tool for human review, not for automated decisions. Key ethical principles:

Transparency: Shows which words triggered flags

Human-in-the-loop: Recommends human review

Bias mitigation: Regular audits recommended

Privacy: Anonymizes usernames in preprocessing

### 📚 Dataset
The dataset contains 47,692 labeled tweets with the following categories:

Religion

Age

Gender

Ethnicity

Other cyberbullying types

Not cyberbullying

### 🔧 Customization
Adding Your Own Model
Train your model and save it as best_model.pkl

Save the vectorizer as tfidf_vectorizer.pkl

Place both files in the models/ directory

The dashboard will automatically use your model

### Modifying the Dashboard
The Streamlit dashboard is highly customizable. Key sections:

Live detection interface

Analytics dashboard with performance metrics

System information

About page with ethical guidelines

📝 License:

This project is for educational purposes. See LICENSE file for details.

🙏 Acknowledgments:

Dataset: Cyberbullying tweets from Twitter

Libraries: scikit-learn, pandas, numpy, matplotlib, seaborn, plotly, streamlit

Research papers: Van Hee et al. (2018), Davidson et al. (2017)
```bash
Python 3.7+

📧 Contact
For questions or feedback, please open an issue on GitHub.
Mohammed.mubarak.eng@gmail.com
pip install -r requirements.txt

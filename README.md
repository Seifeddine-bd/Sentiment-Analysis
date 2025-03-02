# **Algerian Dialect Sentiment Analysis**  
A **sentiment classification** project for the **Algerian Arabic dialect**, using **classical machine learning** and **deep learning (RNNs)** to analyze and classify text into **positive, negative, or neutral** sentiments.  

## **🔍 Overview**  
This project explores **sentiment analysis** of Algerian dialect texts using **traditional ML models** (SVM, Logistic Regression, Naïve Bayes, Decision Tree) and **deep learning models** (LSTM, GRU, RNN). The dataset is sourced from **Facebook and Instagram comments**, preprocessed, and evaluated for model performance.  

## **📌 Features**  
- **Classical ML Approaches**: SVM, Logistic Regression, Decision Tree, Naïve Bayes  
- **Deep Learning Approaches**: LSTM, GRU, RNN  
- **Data Preprocessing**: Stopword removal, tokenization, TF-IDF vectorization, sequence padding  
- **Evaluation Metrics**: Accuracy, Precision, Recall, F1-score  

## **📊 Results Summary**  
| Model                | Accuracy |
|----------------------|---------|
| **SVM**              | 79.44%  |
| **Logistic Regression** | 78.44%  |
| **LSTM**             | 77.56%  |
| **Naïve Bayes**      | 76.81%  |
| **Decision Tree**    | 72.05%  |
| **GRU**              | 70.05%  |
| **RNN**              | 67.86%  |

## **🚀 Installation & Usage**  
1. Clone the repository:  
   ```bash
   git clone https://github.com/your-username/algerian-dialect-sentiment-analysis.git
   cd algerian-dialect-sentiment-analysis
   ```
2. Install dependencies:  
   ```bash
   pip install -r requirements.txt
   ```
3. Run the model training and evaluation:  
   ```bash
   python train.py
   ```

## **📚 Dataset**  
- **Source**: [Kaggle](https://www.kaggle.com/datasets/djougihmehdi/algerian-dialect-review-for-sentiment-analysis)  
- **Size**: 5320 labeled comments  
- **Sentiments**:  
  - 🟢 **Positive**: 10.66%  
  - 🟡 **Neutral**: 55.15%  
  - 🔴 **Negative**: 34.19%  

## **📈 Future Work**  
- Improve deep learning models with **transformers (BERT, RoBERTa)**  
- Expand the dataset for **better generalization**  
- Implement **real-time sentiment analysis API**  

## **📝 License**  
This project is open-source under the **MIT License**.  


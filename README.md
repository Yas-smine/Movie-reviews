# Deep Learning and Neural Networks – IMDb Sentiment Analysis

## 📌 Project Objective
The objective of this project is to **train a neural network to classify IMDb movie reviews** as **positive** or **negative** using **Deep Learning techniques**.  
The project demonstrates the full pipeline of a text classification task, from data preprocessing to model evaluation and reporting.

---

## 📂 Dataset
- **Name:** IMDB Dataset.csv  
- **Description:**  
  The dataset contains movie reviews along with their corresponding sentiment labels:
  - `positive`
  - `negative`

Each review is written in natural language and varies in length and vocabulary.

---

## 🛠️ Tools and Libraries Used
- **Python**
- **Pandas** – data loading and manipulation
- **Matplotlib & Seaborn** – data visualization
- **NLTK** – text preprocessing (tokenization, stopwords removal)
- **Scikit-learn** – TF-IDF vectorization and evaluation metrics
- **TensorFlow / Keras** – neural network modeling and training

---

## 🔍 1. Data Loading and Exploration
- Loaded the dataset using Pandas.
- Explored:
  - Distribution of sentiments (positive vs negative)
  - Review lengths
  - Overall dataset balance

This step ensured the dataset was balanced and suitable for binary classification.

---

## 🧹 2. Data Preprocessing
The following preprocessing steps were applied to clean and prepare the text data:

- Converted all reviews to **lowercase**
- Removed **HTML tags** and **URLs**
- Tokenized text into words
- Removed **stop words**
- Applied **TF-IDF Vectorization** to convert text into numerical features suitable for neural networks

---

## 🧠 3. Model Building
A **Sequential Neural Network** was built using Keras:

- **Input Layer:**  
  Dense layer with ReLU activation (input dimension equals TF-IDF feature size)
- **Hidden Layers:**  
  Dense layers with ReLU activation  
  Dropout layers added to reduce overfitting
- **Output Layer:**  
  Dense layer with Sigmoid activation for binary classification

The model was compiled using:
- **Loss function:** Binary Crossentropy  
- **Optimizer:** Adam  
- **Metric:** Accuracy  

---

## ⚙️ 4. Model Training
- The dataset was split into training, validation, and test sets.
- Training was performed with:
  - Validation split to monitor generalization
  - Early Stopping to prevent overfitting
- Training and validation metrics were tracked across epochs.

---

## 📊 5. Model Evaluation
The final model was evaluated on the **test set** using multiple metrics:

- **Accuracy:** 88.9%
- **ROC-AUC:** 0.95
- **F1-score:** 0.89

### Classification Report Summary
| Class | Precision | Recall | F1-score |
|------|-----------|--------|----------|
| Negative (0) | 0.88 | 0.89 | 0.89 |
| Positive (1) | 0.89 | 0.88 | 0.89 |

### Confusion Matrix
[[4437 524]
[ 584 4455]]

The results show balanced performance across both sentiment classes.

---

## 📈 6. Visualization
The following plots were generated:
- Training vs Validation **Loss**
- Training vs Validation **Accuracy**


---

## 🏁 Conclusion
This project successfully demonstrates how **Deep Learning and Neural Networks** can be applied to **sentiment analysis** tasks.  
The final model achieves strong, balanced performance and serves as a solid foundation for more advanced NLP models.

---


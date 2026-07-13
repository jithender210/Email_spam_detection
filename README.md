# 📧 Email Spam Classification using Machine Learning

A Machine Learning web application that classifies emails as **Spam** or **Not Spam (Ham)** using Natural Language Processing (NLP), **TF-IDF Vectorization**, **Multinomial Naive Bayes**, and **Flask**.

---

## 🚀 Features

- Predict whether an email is Spam or Not Spam
- Text preprocessing and cleaning
- TF-IDF Vectorization
- Multinomial Naive Bayes classifier
- Trained model stored using Pickle
- Easy to deploy and use

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Pickle
 

---

 

## ⚙️ Workflow

```
Dataset
   │
   ▼
Text Cleaning
   │
   ▼
TF-IDF Vectorization
   │
   ▼
Train/Test Split
   │
   ▼
Multinomial Naive Bayes
   │
   ▼
Model Evaluation
   │
   ▼
Save Model (.pkl)
   │
   ▼
Spam / Not Spam Prediction
```

---

## 📊 Machine Learning Pipeline

### 1. Load Dataset

```python
df = pd.read_csv("spam.csv")
```

### 2. Clean Text

- Convert to lowercase
- Remove punctuation
- Remove extra spaces

### 3. Convert Text to Numerical Features

```python
vectorizer = TfidfVectorizer()
```

### 4. Split Dataset

```python
train_test_split()
```

### 5. Train Model

```python
MultinomialNB()
```

### 6. Save Model

```python
pickle.dump(model, open("spam_model.pkl","wb"))
pickle.dump(vectorizer, open("vectorizer.pkl","wb"))
```

---

 

## 💻 Example Prediction

### Input

```
Congratulations!
You have won ₹50,000.
Click here to claim your reward.
```

### Output

```
Spam Email
```

---

### Input

```
Hi Team,

The project meeting is scheduled tomorrow at 10 AM.

Thanks.
```

### Output

```
Not Spam
```

---

## 📦 Model Used

- TF-IDF Vectorizer
- Multinomial Naive Bayes

---

## 📈 Future Improvements

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest
- Deep Learning (LSTM/BERT)
- Email attachment analysis
- User authentication
- Database integration

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push the branch
5. Create a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Y Jithender**

GitHub: https://github.com/jithender210

---

⭐ If you found this project useful, please consider giving it a Star!

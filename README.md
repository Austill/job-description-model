
# 🧠 Bias Detection in Job Descriptions (SDG 5 - Gender Equality)

This project uses **NLP + Machine Learning** to detect **gender-coded language** in job descriptions.  
It supports **SDG 5: Gender Equality**, by helping recruiters write neutral job ads that don’t unconsciously favor a gender.

> “AI can be the bridge between innovation and sustainability.” — UN Tech Envoy

---

## 🚀 Project Overview

- **Goal:** Identify gender-coded bias (masculine, feminine, or neutral) in job descriptions.
- **Dataset:** [Recruitment AI Dataset](https://www.kaggle.com/)
- **Approach:** NLP preprocessing → TF-IDF → Supervised classification
- **ML Type:** *Supervised Learning*
- **Tech Stack:** Python, Pandas, Scikit-learn, NLTK, Matplotlib, Seaborn

---

## 📊 Model Results

| Metric | Feminine | Masculine | Neutral |
|--------|-----------|------------|----------|
| Precision | 1.00 | 1.00 | 1.00 |
| Recall | 1.00 | 1.00 | 1.00 |
| F1-score | 1.00 | 1.00 | 1.00 |

Confusion Matrix:  
![Confusion Matrix](./screenshots/confusion-matrix.png)

Top feminine-coded words, masculine-coded words, and bias summary visualizations can be found in the `screenshots/` folder.

---

## 🔍 How to Run

1. Clone this repo  
   ```bash
   git clone https://github.com/yourusername/bias_detection.git
   cd bias_detection
   ```

2. Install dependencies  
   ```bash
   pip install -r requirements.txt
   ```

3. Run the notebook  
   - Open `bias_detection.ipynb` in **Google Colab** or **Jupyter Notebook**
   - Or run the Python version:
     ```bash
     python bias_detection.py
     ```

---

## 💡 Ethical Reflection

While AI can spot gender-coded words, it’s only as fair as its data.  
If your dataset is biased, your model might reflect those same biases.  
This project encourages *data transparency* and *responsible AI use* for fair recruitment practices.

---

## 🌍 SDG Alignment

**UN SDG 5 — Gender Equality**  
This project empowers organizations to detect and reduce unconscious bias in hiring, promoting equal opportunities for all genders.

---

## 🔗 Google Colab Link

[Open in Colab](https://colab.research.google.com/drive/1-EY_GcpGncZlvyQoyKzO2h_l_dmaUFJG?usp=sharing)

---

## 🧠 Author

Built by **Austin Misaro** 💻  
PLP Software Development Program — AI for Sustainable Development (Week 2)

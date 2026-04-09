# 🧠 Smart Product Pricing Challenge - AMAZON ML HACKATHON 2025

## 📌 Overview

This project focuses on building a machine learning solution to **predict optimal product prices** in an e-commerce setting. The model leverages both **textual product data** and **image features** to understand complex relationships between product attributes and pricing.

---

## 🎯 Problem Statement

In e-commerce, pricing is influenced by multiple factors such as:

* Brand
* Product specifications
* Quantity (Item Pack Quantity)
* Visual appearance

The objective is to develop a model that can **analyze these inputs holistically and predict accurate product prices**. 

---

## 📊 Dataset Description

### 🔹 Features

* `sample_id` → Unique identifier
* `catalog_content` → Combined text (title + description + quantity)
* `image_link` → URL to product image
* `price` → Target variable (only in training data)

### 🔹 Dataset Size

* Training Set → 75,000 samples
* Test Set → 75,000 samples

---

## 🗂️ Project Structure

```
├── dataset/
│   ├── train.csv
│   ├── test.csv
│   ├── sample_test.csv
│   ├── sample_test_out.csv
│
├── src/
│   ├── utils.py        # Image download utilities
│   ├── test.ipynb      # Experimentation notebook
│
├── sample_code.py      # Sample output generation
├── README.md
```

---

## ⚙️ Approach

### 🔹 1. Data Preprocessing

* Clean and tokenize `catalog_content`
* Extract structured features (e.g., quantity, keywords)
* Handle missing values and outliers

### 🔹 2. Feature Engineering

* **Text Features** → TF-IDF / embeddings
* **Image Features** → CNN-based feature extraction
* Combine multimodal features

### 🔹 3. Model Building

* Regression models (Linear, XGBoost, etc.)
* Deep learning models for multimodal learning
* Ensemble techniques for improved performance

### 🔹 4. Evaluation Metric

We use **SMAPE (Symmetric Mean Absolute Percentage Error):**

$$
SMAPE = \frac{1}{n} \sum \frac{|y_{pred} - y_{true}|}{(|y_{true}| + |y_{pred}|)/2}
$$

* Range: 0% → 200%
* Lower is better

---

## 📤 Output Format

The final submission must be a CSV file:

```
sample_id,price
1,299.99
2,149.50
...
```

✔ Must include predictions for **all test samples**
✔ Prices must be **positive float values**

---

## 🚫 Rules & Constraints

* ❌ No external price lookup (strictly prohibited)
* ❌ No web scraping or APIs for pricing data
* ✅ Use only provided dataset
* ✅ Model must be ≤ 8B parameters (MIT/Apache 2.0)

---

## 🏆 Evaluation

* Public leaderboard → 25K samples
* Final evaluation → Full 75K dataset
* Based on:

  * SMAPE score
  * Methodology documentation

---

## 📄 Submission Requirements

1. `test_out.csv` (prediction file)
2. 1-page document including:

   * Methodology
   * Model architecture
   * Feature engineering techniques

---

## 💡 Key Insights

* Multimodal learning (text + image) is crucial
* Feature engineering significantly impacts performance
* Handling outliers improves SMAPE

---

## 🚀 Future Improvements

* Use transformer-based models for text
* Apply Vision Transformers (ViT) for images
* Advanced ensembling strategies

---

## 👥 Team

* Saharsh Arun
* Gurumurthy Seetharaman
* Hem JVK
* MA Shriram

---

## 📜 License

This project follows **MIT/Apache 2.0 License** constraints as per challenge guidelines.

---

## 🔥 Acknowledgment

This project was developed as part of a **Machine Learning Hackathon Challenge** focusing on real-world pricing optimization.

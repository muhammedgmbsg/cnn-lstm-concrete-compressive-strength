# Concrete Compressive Strength Prediction Using CNN and LSTM

This project focuses on predicting **Concrete Compressive Strength** using deep learning-based regression models.

The study compares the performance of:

- 1D Convolutional Neural Network (1D-CNN)
- Long Short-Term Memory (LSTM)

architectures on the Concrete Compressive Strength Dataset.

The models aim to estimate the final compressive strength of concrete mixtures based on material composition and curing age.

---

# Project Objective

Concrete compressive strength is one of the most important parameters in civil engineering and structural safety analysis.

Traditional laboratory methods require approximately 28 days of curing time to determine the final compressive strength of concrete. This process is both time-consuming and costly.

The primary objective of this project is to accelerate strength estimation using deep learning techniques by predicting concrete compressive strength directly from mixture components.

---

# Dataset Information

Dataset Used:

- Concrete Compressive Strength Dataset

### Input Features

The dataset contains 8 numerical input variables:

- Cement
- Blast Furnace Slag
- Fly Ash
- Water
- Superplasticizer
- Coarse Aggregate
- Fine Aggregate
- Age

### Target Variable

- Concrete Compressive Strength

---

# Data Preprocessing

Several preprocessing techniques were applied before training the models.

## Standardization

All features were normalized using `StandardScaler` to eliminate scale differences between variables.

This improved:

- Learning stability
- Convergence speed
- Prediction consistency

---

## Train-Test Split

The dataset was divided into:

- 80% Training Data
- 20% Testing Data

This ensured reliable evaluation on previously unseen samples.

---

## 3D Reshaping

CNN and LSTM models require 3D tensor inputs.

The dataset was reshaped into:

```python
(samples, time_steps, features)
```

format before training.

---

# Deep Learning Architectures

## 1D Convolutional Neural Network (1D-CNN)

The 1D-CNN model was designed to capture local feature interactions between concrete mixture components.

### Architecture

- 1D Convolution Layer
- 128 Filters
- Dense Layers
- Regression Output Layer

### Technical Advantages

- Learns nonlinear feature relationships
- Captures local patterns efficiently
- Strong regression capability for tabular datasets

### Performance

The CNN model achieved the highest regression performance among the tested architectures.

| Model | R2 Score |
|---|---|
| CNN (1D-Conv) | 0.9097 |

---

## Long Short-Term Memory (LSTM)

The LSTM architecture was implemented to model sequential dependencies between concrete components and curing age.

### Architecture

- LSTM Layer
- Dense Layers
- Regression Output Layer

### Technical Advantages

- Learns sequential dependencies
- Models long-term relationships
- Captures temporal interactions between variables

### Performance

| Model | R2 Score |
|---|---|
| LSTM | 0.9085 |

---

# Comparative Performance Analysis

Both deep learning architectures achieved over 90% prediction performance on the test dataset.

## CNN Analysis

The CNN model slightly outperformed the LSTM architecture.

This indicates that:

- Local feature extraction is highly effective for concrete mixture analysis
- Relationships such as water/cement ratio and additive interactions were successfully learned

---

## LSTM Analysis

The LSTM architecture also demonstrated strong regression capability.

The model effectively captured:

- Age-related strength development
- Sequential relationships between material components

---

# Visual Evaluation

Prediction graphs demonstrated strong agreement between predicted and actual concrete strength values.

The proximity of prediction points to the reference line indicates:

- Low prediction error
- Strong generalization capability
- High model reliability

---

# Engineering Significance

The obtained results demonstrate the applicability of deep learning techniques in construction engineering and material science.

Potential benefits include:

- Reducing expensive laboratory experiments
- Accelerating concrete mix design
- Improving structural safety analysis
- Optimizing material consumption
- Supporting intelligent engineering systems

---

# Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

---

# Project Structure

```bash
├── dataset/
├── models/
├── notebooks/
├── results/
├── graphs/
├── train.py
├── evaluate.py
├── requirements.txt
└── README.md
```

---

# Future Improvements

Potential future developments include:

- Hybrid CNN-LSTM architectures
- Hyperparameter optimization
- Ensemble regression models
- Real-time prediction systems
- Explainable AI integration
- Larger construction material datasets

---

# Conclusion

This project demonstrates that deep learning architectures can successfully solve complex regression problems in concrete compressive strength prediction.

Both CNN and LSTM models achieved highly successful prediction performance with R2 scores above 0.90.

Among the tested architectures, the 1D-CNN model achieved slightly superior performance, highlighting the effectiveness of convolutional feature extraction in engineering-based tabular datasets.

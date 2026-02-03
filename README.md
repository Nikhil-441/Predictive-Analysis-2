# 📊 Probability Density Estimation using Roll-Number-Parameterized Non-Linear Transformation

This repository demonstrates an end-to-end workflow for **learning a probability density function (PDF)** from real-world environmental data using **non-linear transformations**, **histogram-based density estimation**, and **numerical optimization**.

The project uses the **NO₂ feature** from the *India Air Quality Dataset* and applies a **roll-number-parameterized transformation** to personalize the model before fitting a **Gaussian-like PDF**.

---

## 📌 Project Motivation

Real-world data often deviates from ideal statistical assumptions.  
Instead of directly fitting a probability model on raw data, this project:

- Applies a **custom non-linear transformation**
- Learns PDF parameters **from transformed data**
- Demonstrates how **numerical optimization** can recover meaningful statistical structure

This approach is especially useful in:
- Environmental data modeling
- Personalized machine learning pipelines
- Exploratory density estimation

---

## 🧠 Mathematical Formulation

### 1️⃣ Non-Linear Transformation

Each NO₂ value \( x \) is transformed using a roll-number-dependent function:

\[
z = x + a_r \sin(b_r x)
\]

Where:
- \( a_r \) and \( b_r \) are constants derived from the roll number
- This ensures **personalization of the transformation**



### 2️⃣ Probability Density Function Model

The transformed variable \( z \) is modeled using a Gaussian-like PDF:

\[
\hat{p}(z) = c \, e^{-\lambda (z - \mu)^2}
\]

Where:
- \( c \) → scale parameter  
- \( \lambda \) → rate (controls spread)  
- \( \mu \) → center (mean-like parameter)

---

## 🔍 Parameter Estimation Strategy

1. Compute histogram of transformed values \( z \)
2. Normalize histogram to obtain empirical density
3. Use **non-linear curve fitting** to estimate:
   - `scale (c)`
   - `rate (λ)`
   - `center (μ)`

---
```mermaid
flowchart TD
    A[Load Air Quality Dataset] --> B[Extract NO2 Feature]
    B --> C[Data Cleaning and Preprocessing]
    C --> D[Compute ar and br from Roll Number]
    D --> E[Apply Non-linear Transformation]
    E --> F[Construct Probability Density Histogram]
    F --> G[Define Gaussian-like PDF]
    G --> H[Estimate PDF Parameters]
```


## 📈 Learned Parameters

From optimization:

```text
Estimated Parameters:
scale  = 0.030666
rate   = 0.003090
center = 20.279807
alpha =0.3
beta=1.5

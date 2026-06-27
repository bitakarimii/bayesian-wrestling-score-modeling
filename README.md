# Bayesian Wrestling Score Modeling

This project models the international match scores of a professional wrestler using statistical and Bayesian methods.

## Project Overview

The goal of this project is to analyze and model wrestling match scores using:

- Normal distribution modeling
- Bayesian updating
- Mixture models
- Gibbs Sampling

The project starts with historical match scores, estimates a normal distribution, updates the prior belief using new observations, and then extends the model using a latent readiness variable.

## Methods

### Step 1: Normal Distribution Modeling

Historical scores are modeled using a normal distribution. The mean and standard deviation are estimated from the observed data, and simulated samples are generated from the fitted distribution.

### Step 2: Bayesian Updating

New scores from 2022 are used to update the prior belief about the wrestler's average score. The posterior distribution is estimated and compared with the prior distribution.

### Step 3: Mixture Model

A latent binary readiness variable is introduced to represent whether the wrestler is well-prepared or not. This creates a mixture model with two score distributions.

### Step 4: Gibbs Sampling

Gibbs Sampling is used to generate samples from the posterior distribution when the model becomes more complex due to the latent variable.

## Tools and Libraries

- Python
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
bayesian-wrestling-score-modeling/
├── notebook/
│   └── bayesian_wrestling_score_modeling.ipynb
├── src/
├── presentation/
│   └── project_presentation.pdf
├── figures/
├── README.md
└── requirements.txt
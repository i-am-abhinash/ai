# House Price Prediction

<p align="center">
  <img src="./docs/readme-hero.svg" width="100%" alt="House Price Prediction — Linear regression from first principles" />
</p>

<p align="center">
  <a href="#overview">Overview</a> &nbsp;·&nbsp; <a href="#technology-stack">Technology Stack</a> &nbsp;·&nbsp; <a href="#getting-started">Getting Started</a> &nbsp;·&nbsp; <a href="#project-structure">Project Structure</a>
</p>

**A from-scratch linear regression experiment in Python.**

## Overview

This notebook estimates house prices using the number of bedrooms as a single input feature. It implements linear prediction, mean squared error and gradient descent directly with NumPy.

## Technology Stack

- Python
- NumPy and Pandas
- Jupyter Notebook

## Getting Started

```bash
git clone https://github.com/i-am-abhinash/ai.git
cd ai
pip install numpy pandas jupyter
jupyter notebook main.ipynb
```

Run the notebook cells in order with the supplied CSV in the same directory.

## Project Structure

- `main.ipynb` — model training and prediction experiment
- `House Price Prediction Dataset.csv` — input dataset

## Limitations

This is an educational experiment using a single feature; it does not establish real-world valuation accuracy.

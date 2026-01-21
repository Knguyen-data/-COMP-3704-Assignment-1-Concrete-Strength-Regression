# Concrete Compressive Strength Prediction

Multilinear regression model to predict concrete compressive strength using TensorFlow.

## Dataset

UCI Machine Learning Repository - Concrete Compressive Strength Data Set  
Source: I-Cheng Yeh, "Modeling of strength of high performance concrete using artificial neural networks," Cement and Concrete Research, Vol. 28, No. 12, pp. 1797-1808 (1998).

## Features

- Cement (kg/m3)
- Blast Furnace Slag (kg/m3)
- Fly Ash (kg/m3)
- Water (kg/m3)
- Superplasticizer (kg/m3)
- Coarse Aggregate (kg/m3)
- Fine Aggregate (kg/m3)
- Age (days)

## Target

Concrete compressive strength (MPa)

## Setup

```bash
pip install -r requirements.txt
```

## Usage

Open and run `Concrete_Strength_Prediction.ipynb` in Jupyter Notebook or VS Code.

## Results

- Training RMSE: ~10.2 MPa
- Test RMSE: ~10.9 MPa
- Recommended uncertainty for engineers: ±22 MPa (2x RMSE)

Neural Network and Deep Learning - Assignment 1

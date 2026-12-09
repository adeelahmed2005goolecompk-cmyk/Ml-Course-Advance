# 71-Inference-of-model

## 1. Introduction

Model inference is the process of using a previously trained machine learning model to make predictions on new data. The model does not need to be trained again; it is loaded from a saved file and used to generate predictions.

## 2. Importing Joblib

```python
import joblib
```

`joblib` is a Python library commonly used to save and load trained machine learning models.

## 3. Loading the Trained Model

```python
model = joblib.load("regression_model.pkl")
```

`joblib.load()` loads the previously saved model from the `regression_model.pkl` file.

## 4. Preparing New Data

```python
new_data = [[10]]
```

This is the new input data supplied to the model. In this example, `10` represents the number of working hours. The input must have the same feature structure used when training the model.

## 5. Making Predictions

```python
prediction = model.predict(new_data)

print("Predicted salary:", prediction[0])
```

The `predict()` method uses the loaded model to estimate the output for the new input. `prediction[0]` accesses the first predicted value.

## 6. Complete Code

```python
import joblib

# Load trained model
model = joblib.load("regression_model.pkl")

# New data
new_data = [[10]]

# Make prediction
prediction = model.predict(new_data)

print("Predicted salary:", prediction[0])
```

## 7. Workflow

```text
Train and Save Model
        |
Load Saved Model
        |
Prepare New Input Data
        |
Call predict()
        |
Get Predicted Result
```

## 8. Important Note

The saved model file must be available at the specified path. The new input must contain the same features, in the same order and compatible format, that the model expects. Only load model files from trusted sources.

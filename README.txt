# COSC2779 Assignment 1 – White Blood Cell Classification

## Files included
- `a1_s3933558.ipynb` – Main Jupyter Notebook with code, analysis, and results.
- `s3933558_predictions.csv` – Predictions for the future dataset in required format.
- `README.txt` – This instruction file.

## How to run
1. Place the provided dataset files (`dev_data_2025.csv`, `future_data_2025.csv`, and the `Images/` folder) in the same directory as the notebook.  
2. Open `a1_s3933558.ipynb` in **AWS SageMaker** (or any Jupyter environment with TensorFlow 2).  
3. Run all cells in order (**Kernel → Restart & Run All** recommended).  
4. The notebook will train the model, display results (accuracy, F1, confusion matrix), and generate the predictions file.

## Dependencies
- Python 3.8+  
- TensorFlow 2.x  
- pandas  
- numpy  
- matplotlib  
- scikit-learn  

## Predictions
Running the final section of the notebook will create `s3933558_predictions.csv` automatically in the working directory. This file is formatted exactly as required.

## Demo Video
Link to demo video (OneDrive):  
https://rmiteduau-my.sharepoint.com/:v:/g/personal/s3933558_student_rmit_edu_au/EUzVBhFN5JVDuQ498ctZplEBhIlimoAgJc3hA7tDQdvCsg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=RVeVsR
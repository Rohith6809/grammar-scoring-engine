# Grammar Scoring Engine – SHL Assessment

## Project Overview
This project builds a Grammar Scoring Engine that predicts grammar scores (0–5) from spoken audio samples. The model analyzes speech recordings and estimates grammar quality based on extracted audio features.

#Model Performance
Validation RMSE: 0.67
Pearson Correlation: 0.56

Model Used: RandomForestRegressor
Feature Engineering: MFCC, Chroma, Spectral Contrast, RMS, ZCR

## Objective
The objective of this project is to develop a machine learning model that can evaluate spoken grammar automatically using audio processing techniques.

## Dataset
The dataset contains:
- Audio recordings (45–60 seconds)
- MOS Likert Grammar Scores (0–5)

Dataset Source:
SHL Labs – Audio Grammar Scoring Challenge

## Approach

### 1. Data Processing
- Load audio files
- Preprocess speech signals

### 2. Feature Extraction
Extract audio features such as:
- MFCC (Mel Frequency Cepstral Coefficients)
- Spectral features
- Acoustic features

### 3. Model Training
Train a machine learning model using the extracted features to predict grammar scores.

### 4. Prediction
Generate grammar score predictions for test audio samples.

## Technologies Used
- Python
- Librosa
- NumPy
- Pandas
- Scikit-learn
- Kaggle Notebook

## Project Structure
grammar-scoring-engine
│
├── notebook.ipynb
├── README.md


## How to Run
1. Open the notebook in Kaggle or Jupyter.
2. Install required libraries.
3. Run all cells.
4. The model will generate grammar score predictions.

## Author
Rohith K  
GitHub: https://github.com/Rohith6809

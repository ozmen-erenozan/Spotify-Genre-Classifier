# Spotify Genre Classifier

This machine learning project aims to predict the music genre of songs based on their audio features using Spotify data.

## About the Project

**Goal:** To classify songs into their respective genres (e.g., Pop, Rock, Electronic) by analyzing audio characteristics such as danceability, energy, acousticness, and tempo.

**Models Used:**
- XGBoost
- Random Forest
- Support Vector Machines (Linear SVM)
- Voting Classifier (Ensemble of models)

**Target Genres:**
- Classical/Ambient
- Electronic
- Hip-Hop/R&B
- Jazz/Blues/Folk
- Pop
- Rock/Metal
- World/Latin

## Installation

1. Clone this repository.
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Dataset

The project uses `spotify_data.csv` (Raw data) and `spotify_data_cleaned.csv` (Processed data).
**Note:** Due to their large file size (>100MB), the dataset files are **not** included in this repository. You must add the dataset files to the project directory manually to run the notebooks.

## Project Structure

- `veri_temizleme-ozellik_muhendisligi.ipynb`: Data cleaning, outlier analysis, and Feature Engineering.
- `XGBoost.ipynb`: Classification using the XGBoost model.
- `RandomForest.ipynb`: Classification using the Random Forest model.
- `LinearSVM.ipynb`: Classification using the SVM model.
- `requirements.txt`: List of required Python libraries.

## Results

Performance metrics and model comparisons are detailed within the respective notebook files.

# Predicting the Beats-per-Minute of Songs 🎵

A machine learning project focused on predicting the BPM (Beats Per Minute) of songs using audio features and characteristics. This project implements multiple approaches including traditional ensemble methods and automated machine learning techniques.

## 📋 Project Overview

This repository contains two comprehensive Jupyter notebooks that tackle the problem of predicting song tempo (BPM) using various audio features. The project explores different machine learning approaches, from manual feature engineering with ensemble models to automated solutions using AutoGluon.

## 📊 Dataset

**Dataset Source**: [Kaggle Playground Series S5E9 - BPM Prediction](https://www.kaggle.com/competitions/playground-series-s5e9/data)

## 🎯 Objective

The main goal is to accurately predict the Beats Per Minute (BPM) of songs based on their audio characteristics such as:
- Energy levels
- Audio loudness
- Rhythm scores
- Mood scores
- Vocal content
- Instrumental scores
- Acoustic quality
- Track duration

## 📁 Repository Structure

```
├── pred-beat-1.ipynb          # Traditional ML approach with ensemble methods
├── pred_beat_2.ipynb          # AutoML approach using AutoGluon
└── README.md                  # This file
```

## 🔬 Methodology

### Approach 1: Traditional Ensemble Methods (`pred-beat-1.ipynb`)

**Data Preprocessing & EDA:**
- Comprehensive exploratory data analysis
- Missing value analysis
- Statistical summaries and distributions
- Correlation analysis and feature importance

**Feature Engineering:**
- Interaction features (Energy × Loudness, Rhythm × Mood)
- Ratio features (Vocal/Instrumental, Acoustic/Energy)
- Polynomial features (squared terms)
- Quality score combinations
- Time-based normalization

**Model Implementation:**
- **CatBoost Regressor**: Gradient boosting with categorical feature handling
- **LightGBM**: Fast gradient boosting framework
- **XGBoost**: Extreme gradient boosting
- **Model Blending**: 60/40 weighted average of top two performing models

**Performance Optimization:**
- GPU acceleration for faster training
- Early stopping to prevent overfitting
- Hyperparameter tuning for optimal performance

### Approach 2: Automated Machine Learning (`pred_beat_2.ipynb`)

**AutoGluon Implementation:**
- Automated feature engineering
- Multiple model training and stacking
- Automated hyperparameter optimization
- Model ensemble and selection
- Best quality preset for optimal results

**Key Features:**
- Kaggle data integration
- Automated model leaderboard generation
- Time-limited training (10 minutes)
- Root Mean Squared Error (RMSE) optimization

## 🛠️ Technologies Used

- **Python 3.x**
- **Data Manipulation**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Machine Learning**: 
  - CatBoost
  - LightGBM
  - XGBoost
  - AutoGluon
- **Development Environment**: Jupyter Notebooks
- **Platform**: Kaggle (with GPU support)

## 📊 Key Features

### Feature Engineering Techniques
1. **Interaction Features**: Capturing combined effects of multiple variables
2. **Ratio Features**: Understanding relationships between audio characteristics
3. **Polynomial Features**: Capturing non-linear relationships
4. **Quality Scores**: Aggregated audio quality metrics
5. **Time-based Normalization**: Per-second audio metrics

### Model Evaluation
- Root Mean Squared Error (RMSE) as primary metric
- Training performance comparison
- Model leaderboard analysis
- Ensemble blending strategies

## 🚀 Getting Started

### Prerequisites
```bash
pip install numpy pandas matplotlib seaborn
pip install catboost lightgbm xgboost
pip install autogluon
pip install kagglehub
```

### Usage

1. **Clone the repository**
```bash
git clone <repository-url>
cd Predicting-the-Beats-per-Minute-of-Songs
```

2. **For Traditional ML Approach:**
   - Open `pred-beat-1.ipynb`
   - Update data paths to your dataset location
   - Run all cells sequentially

3. **For AutoML Approach:**
   - Open `pred_beat_2.ipynb`
   - Configure Kaggle credentials
   - Run all cells sequentially

### Data Requirements

The project expects CSV files with the following structure:
- `train.csv`: Training data with BPM labels
- `test.csv`: Test data for predictions
- `sample_submission.csv`: Submission format reference

**Required Features:**
- `id`: Unique identifier
- `Energy`: Energy level of the track
- `AudioLoudness`: Loudness measurement
- `RhythmScore`: Rhythm characteristics
- `MoodScore`: Mood/emotional content
- `VocalContent`: Vocal presence
- `InstrumentalScore`: Instrumental content
- `AcousticQuality`: Acoustic characteristics
- `TrackDurationMs`: Duration in milliseconds
- `BeatsPerMinute`: Target variable (training only)

## 📈 Results & Performance

Both approaches demonstrate effective BPM prediction capabilities:

- **Traditional Ensemble**: Combines three powerful gradient boosting models with strategic blending
- **AutoGluon**: Leverages automated machine learning for optimal model selection and stacking
- **Evaluation Metric**: Root Mean Squared Error (RMSE)
- **Hardware**: GPU-accelerated training for improved performance

## 🔍 Key Insights

1. **Feature Importance**: Energy and rhythm-related features show strong correlation with BPM
2. **Model Performance**: Ensemble methods consistently outperform individual models
3. **Feature Engineering**: Interaction and ratio features significantly improve prediction accuracy
4. **AutoML Benefits**: AutoGluon provides competitive results with minimal manual tuning

## 🤝 Contributing

Contributions are welcome! Please feel free to:
- Report bugs or issues
- Suggest improvements
- Add new features or models
- Improve documentation

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Kaggle for providing the dataset and computing resources
- The open-source machine learning community
- AutoGluon team for the automated ML framework
- Gradient boosting library developers (CatBoost, LightGBM, XGBoost)

---

**Note**: This project was developed as part of a machine learning competition/challenge focused on audio feature analysis and tempo prediction.

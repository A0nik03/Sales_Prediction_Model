
# 🛍️ Store Sales Prediction

This project focuses on predicting daily sales for a chain of stores using machine learning models such as **Random Forest Regressor** and **LightGBM**. The goal is to minimize the RMSLE (Root Mean Squared Logarithmic Error) for better forecasting accuracy.

---

## 📂 Project Structure

```
.
├── data/              # Can be downloaded from Google Drive
├── .venv/             # Can be downloaded from Google Drive
├── submission.csv     # Final submission file for predictions
├── Store_Sales_Prediction.ipynb    # EDA and Training script
├── README.md          # Project documentation
├── .gitignore         # Git ignore rules
```

---

## ⚙️ Features

- **Data preprocessing**
- **Feature engineering**
- **Model training and tuning**
- **Custom RMSLE evaluation**
- **Submission file generation**

---

## Models Used

- ✅ Random Forest Regressor with hyperparameter tuning via `RandomizedSearchCV`
- ✅ LightGBM Regressor with custom RMSLE scoring
- Cross-validation and grid/random search used for optimal performance
---

## Data

The dataset includes store information, date, and past sales. You must place the dataset files in the `/data` directory (this folder is excluded from Git via `.gitignore`).

---

## Evaluation Metric

- Root Mean Squared Logarithmic Error (RMSLE)  
- Target RMSLE: **below 0.9**

---

## Getting Started

1. Clone the repository
2. Download Data Files from here: `https://drive.google.com/drive/folders/1-TRNwuzXbBzArAWlKkyxyXT8gco26b0C?usp=sharing`
3. Set up the virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```
4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
5. Run training:
   ```bash
   python train.py
   ```

---

## License

This project is for educational purposes.

---

## Contributing

Pull requests are welcome. Feel free to fork this repo and improve on the model or add new features.

# House Price Prediction and Customer Matching

A desktop application that estimates house prices with machine learning and sorts the available houses for each customer according to their budget and needs. The interface is in Persian, and all prices are in **million tomans**.

## Features

- Compares five regression algorithms and picks the best one by the metric you choose
- Estimates the price of a single house from its details
- Sorts every house into a category for every customer, with a score and the reasons
- Flags houses whose asking price is far from the estimate
- Reports missing or invalid values in the CSV files
- Exports the results to Excel

## Installation

```bash
pip install pandas numpy scikit-learn joblib openpyxl
python house_app.py
```

Tkinter is also required. It is included in the standard Python installer for Windows.

## Quick Start

1. **Data and training tab:** select `houses.csv`, choose a metric, and start training.
2. **Price estimate tab:** enter the details of a house to get its estimated price.
3. **Customers tab:** select `customers.csv`, run the matching, and optionally save the results to Excel.

Sample files are included. The application can also generate them with its sample data button.

## Input Files

The column names must be written in Persian, exactly as shown.

### Houses

| Column | Meaning | Allowed values |
|---|---|---|
| `کد` | House code | any text |
| `محله` | District | any text |
| `متراژ` | Area in square meters | 15 to 2000 |
| `خواب` | Bedrooms | 0 to 15 |
| `سن_بنا` | Building age in years | 0 to 100 |
| `طبقه` | Floor | -3 to 60 |
| `آسانسور` | Elevator | 0 or 1 |
| `پارکینگ` | Parking | 0 or 1 |
| `انباری` | Storage room | 0 or 1 |
| `قیمت` | Asking price | may be empty |

At least 30 houses with a price are needed for training.

### Customers

| Column | Meaning |
|---|---|
| `نام` | Customer name (required) |
| `بودجه` | Budget (required) |
| `حداقل_متراژ` | Minimum area |
| `حداقل_خواب` | Minimum number of bedrooms |
| `محله‌ها` | Preferred districts, separated by `\|` (empty means any) |
| `پارکینگ` | 1 if parking is required |
| `آسانسور` | 1 if an elevator is required |

## How It Works

### 1. Data preparation

Persian and Arabic digits are converted to Latin digits. Invalid values are reported and treated as missing. Missing numbers are filled with the median, missing districts with the most frequent one. Numbers are standardized and districts are one-hot encoded.

### 2. Model training

Houses with a price are split into 80% training data and 20% test data. Five algorithms are compared with 5-fold cross-validation on the training data:

- Ridge Regression
- Random Forest
- Extra Trees
- Gradient Boosting
- K-Nearest Neighbors

The best model is chosen by its cross-validation result. The test data plays no part in the choice and shows how the models perform on unseen houses. The chosen model is saved as `house_model.joblib`.

| Metric | Meaning | Better |
|---|---|---|
| MAE | Average absolute error | lower |
| RMSE | Error that penalizes large mistakes more | lower |
| MAPE | Average percentage error | lower |
| R2 | Share of price variation explained | higher |

### 3. Price estimates

For houses that already have a price, the estimate used in matching is produced by a copy of the model that did not see that house (5-fold cross-prediction). This keeps the model from simply repeating the asking price.

| Price status | Condition |
|---|---|
| Below estimate | asking price is less than 90% of the estimate |
| Fair | asking price is within 10% of the estimate |
| Above estimate | asking price is more than 110% of the estimate |

### 4. Customer matching

Each house is checked against each customer's budget, minimum area, minimum bedrooms, districts, parking and elevator. The asking price is compared with the budget, or the estimate if there is no asking price.

| Category | Condition |
|---|---|
| Perfect match (`کاملاً مناسب`) | every requirement is met |
| Close match (`نزدیک به خواسته`) | exactly one requirement is unmet and the price is at most 10% over budget |
| Not suitable (`نامناسب`) | everything else |

The score starts at 100, loses 20 points for each unmet requirement and more for exceeding the budget, and gains or loses up to 10 points depending on the asking price compared with the estimate. It is limited to the range 0 to 100.

The screen shows up to 500 houses per customer. The Excel file contains all results.

## Limitations

- The sample data is synthetic and does not reflect real market prices.
- The estimates are not a professional property valuation.
- Prices change over time, so retrain the model with recent data.
- The model only knows the districts and ranges found in its training data.
- Only open model files you created yourself, because loading a `joblib` file can run code.

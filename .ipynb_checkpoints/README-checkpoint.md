# Freight rate prediction

Spooter predicts which freight rates (in USD) will be set for a set of truckloads. It uses 48,000 shipments between January and October 2025 to predict rates for another 12,000 shipments during November and December. A further graph shows how predictions are updated for one particular shipment each day.

## Running

Using Python 3.12, open a terminal in the directory containing both Spooter notebooks and the `requirements.txt` file. Ensure that you also retain the four input files and `Score.py` in this directory.

## Input

| File | Description |
|---|---|
| `train-test.csv` | Historical shipments – with posted rates. |
| `validation.csv` | Shipments for November and December – to be priced. |
| `validation-predictions-template.csv` | Shipment identifiers and required sequence for making predictions. |
| `december-chart-inputs.csv` | One specific shipment per day in December. |

First create a new Python environment and then start Jupyter.

### Windows (PowerShell)

```powershell
py -3.12 -m venv .venv

.\.venv\Scripts\python.exe -m pip install -r requirements.txt

.\.venv\Scripts\python.exe -m notebook
```

### macOS or Linux

```bash
python3.12 -m venv .venv

.venv/bin/python -m pip install -r requirements.txt

.venv/bin/python -m notebook
```

Open `Spooter Assesment.ipynb` and click on **Restart kernel and Run All Cells**. This executes a series of processes to check data, test different models and generate Spooter’s predictions.

**Re-running will replace existing prediction files. Do not alter any of the input files.**

You can also run `02_EDA.ipynb` to explore 38,477 shipments between January and August. Graphs show how rates vary according to distance, vehicle type, weight and origin-destination along with information relating to market conditions and time – all of which are used by Spooter to make predictions.

## Model and validation

A Ridge regression model is used to predict the natural log of freight rates per mile. This minimises the effect of any inaccuracies and also takes account of different directions of travel using previous shipments to inform predictions. Rates per mile are then multiplied by distance to give an estimated price.

For each testing exercise, training data included shipments prior to those being tested. Where weight and market index information was absent, corresponding information from the training data was used. As mentioned above, the key measure of model effectiveness is the mean absolute error (MAE) – expressed in USD – for each set of shipments.

| Training period | Evaluation period | Shipments | MAE |
|---|---|---:|---:|
| Jan–Feb | Mar–Apr | 9,855 | $90.95 |
| Jan–Apr | May–Jun | 9,696 | $88.93 |
| Jan–Jun | Jul–Aug | 9,671 | $82.75 |
| **All three** | | **29,222** | **$87.57** |
| Jan–Aug | Sep–Oct | 9,523 | $88.61 |

Note that within the aggregate analysis each shipment is analysed once. Shipments for September and October were already used to test a different model (Huber regression), and the Ridge model results for these months are used to provide a further point of reference. The final model was re-trained using all 48,000 shipments.

## Checking predictions

Again without re-training, you can check the predictions that have been stored by opening a terminal in the project directory.

### Windows (PowerShell)

```powershell
.\.venv\Scripts\python.exe Score.py --predictions validation_predictions.csv --december-predictions december_predictions.csv
```

### macOS or Linux

```bash
.venv/bin/python Score.py --predictions validation_predictions.csv --december-predictions december_predictions.csv
```

This confirms that 12,000 shipment identifiers are present in `validation_predictions.csv`, together with positive rate values. It also confirms that 31 daily predictions are in `december_predictions.csv`.

A ‘December chart’ showing predicted rates for a 360-mile Dry Van shipment from Lexington to Fort Wayne (carrying 32,000 lb) is then produced. We will use this to analyse Spooter’s predictions.

As mentioned, the November and December posted rates are not given. The checking process confirms the files and generates the graph. Following this, the Spotter application works out the prediction error following submission.
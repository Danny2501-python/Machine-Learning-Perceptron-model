# Food Export Classification with a Multilayer Perceptron

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="assets/food-export-ship-motion.webp">
  <img src="assets/food-export-3d.webp" alt="3D fields and an export port beneath a neural network">
</picture>
[View the animated cargo ship](assets/food-export-ship-motion.webp?raw=true)

Predict whether a food product's export value in a given country will meet a threshold three years later. This 2024 machine learning coursework project uses FAOSTAT data and compares a TensorFlow multilayer perceptron (MLP) with several baseline classifiers.

[Open the notebook](Draft.ipynb) · [Run locally](#run-locally) · [Explore the dataset](#dataset) · [Coursework documentation](README.docx)

## From data to predictions

```mermaid
flowchart LR
    A["FAOSTAT CSVs"] --> B["Clean and join data"]
    B --> C["Select features and balance classes"]
    C --> D["Train and evaluate classifiers"]
    D --> E["Export predictions"]
```

The notebook builds a binary target from the export value three years ahead. It uses Extra Trees for feature selection, compares logistic regression, random forest, gradient boosting, and XGBoost, and trains a Keras MLP with early stopping.

The notebook displays learning curves and a confusion matrix. It also writes `classification_results.csv` with row IDs, true labels, and predicted classes.

## Run locally

Use Python 3.12 and run these commands from the repository root. The dataset is bundled in the project archive.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install \
  numpy==1.26.4 pandas==2.2.3 scipy==1.13.1 matplotlib==3.9.4 \
  seaborn==0.13.2 statsmodels==0.14.4 scikit-learn==1.5.2 \
  xgboost==2.0.3 tensorflow-cpu==2.18.1 imbalanced-learn==0.12.4 \
  category-encoders==2.6.4 notebook==7.3.3
python -m ipykernel install --prefix "$VIRTUAL_ENV" --name perceptron --display-name "Python (Perceptron)"
unzip -n "Machine Learning.zip" 'Machine Learning/*.csv'
cp -n Draft.ipynb "Machine Learning/Draft.ipynb"
cd "Machine Learning"
PIP_NO_INDEX=1 jupyter notebook Draft.ipynb
```

Select **Python (Perceptron)** and run the notebook from top to bottom. Keep the notebook beside the extracted CSVs so its relative paths resolve. `PIP_NO_INDEX=1` keeps the notebook's inline package commands on the installed versions.

## Dataset

The coursework dataset covers 13 categories from [FAOSTAT](https://www.fao.org/faostat/en/#home), whose database provides food and agriculture statistics for over 245 countries. Each category includes country (`Area`) and year (`Year`). Coverage, variables, and units vary by file. [FAOSTAT glossary](https://www.fao.org/faostat/en/#definitions)

| Category | Variables |
| --- | --- |
| [Consumer prices](https://www.fao.org/faostat/en/#data/CP) | Food price index, food inflation, and month |
| [Crop production](https://www.fao.org/faostat/en/#data/QCL) | Yield by crop |
| [Emissions](https://www.fao.org/faostat/en/#data/GCE) | Crop methane and nitrous oxide, and drained-soil carbon dioxide and nitrous oxide. [Additional emissions data](https://www.fao.org/faostat/en/#data/GV) |
| [Employment](https://www.fao.org/faostat/en/#data/OEA) | Total employment and mean weekly hours in agriculture, forestry, and fishing |
| [Exchange rates](https://www.fao.org/faostat/en/#data/PE) | Currency, local currency units per US dollar, and month |
| [Fertilizer use](https://www.fao.org/faostat/en/#data/RFB) | Agricultural use by fertilizer category |
| [Food balances](https://www.fao.org/faostat/en/#data/FBS) | Import and export quantities, food use, losses, and other uses by crop and livestock product |
| [Food security](https://www.fao.org/faostat/en/#data/FS) | Cereal import dependency, dietary energy adequacy, per-capita food production and supply variability, irrigation, political stability, anaemia, low birthweight, protein supply, and food imports as a share of merchandise exports |
| [Food trade](https://www.fao.org/faostat/en/#data/TCL) | Import and export values |
| [Foreign direct investment](https://www.fao.org/faostat/en/#data/FDI) | Total FDI inflows and outflows, plus sector-level flows for agriculture, forestry, fishing, food, beverages, and tobacco |
| [Land temperature](https://www.fao.org/faostat/en/#data/ET) | Temperature change, standard deviation, and month |
| [Land use](https://www.fao.org/faostat/en/#data/RL) | Area by land-use category |
| [Pesticide use](https://www.fao.org/faostat/en/#data/RP) | Agricultural use and use per cropland area or production value by pesticide category |

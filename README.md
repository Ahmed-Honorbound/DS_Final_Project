# Building Design and Energy Needs

Team Game Theory · Data Science Fundamentals 3780

How do building geometry, orientation, and glazing relate to heating and cooling loads? Can those design features predict loads for a building shape the model has never seen? This project uses exploratory data analysis and regression to answer those questions using simulated residential buildings.

## Dataset

The UCI Energy Efficiency dataset contains 768 designs simulated in Ecotect across 12 building geometries. Each geometry has 64 configurations that vary in orientation and glazing. The targets are **heating load** and **cooling load**. [UCI Energy Efficiency dataset](https://doi.org/10.24432/C51307)

| Feature group | Inputs |
| --- | --- |
| Geometry | Relative compactness, surface area, wall area, roof area, and overall height |
| Glazing | Glazing area and glazing area distribution |
| Orientation | Cardinal direction |

The analysis renames the original columns, removes blank rows when present, and treats orientation and glazing distribution as categorical features.

## Modeling and evaluation

We trained separate models for heating and cooling using K-nearest neighbors (KNN), Ridge regression, RBF support vector regression (SVR), and random forest. We tuned 79 hyperparameter settings per target with three-fold grouped cross-validation and selected models by mean absolute error (MAE).

We grouped designs by geometry so that variations of the same shape stayed together. Nine geometries (576 designs) were used for training and validation, and three unseen geometries (192 designs) were held out for testing. We evaluated MAE, RMSE, and R² against a baseline that predicts the training-set mean.

## Findings

- **Heating and cooling loads rose together.** Pearson correlation was 0.976. Of the designs in the lowest heating-load quartile, 87% were also in the lowest cooling-load quartile.
- **Overall height and roof area had the strongest correlations with both loads among the numeric features.** Overall height was positively associated with both loads, and roof area was negatively associated.
- **Geometry contributed the most to the selected SVR models' predictions.** Shuffling geometry features increased prediction error more than shuffling glazing or orientation. Orientation had little effect in this analysis.

| Target | Model selected by cross-validation | Selected model test MAE | Lowest observed test MAE (KNN) | Baseline test MAE |
| --- | --- | ---: | ---: | ---: |
| Heating load | RBF SVR | 3.235 | 1.586 | 8.268 |
| Cooling load | RBF SVR | 3.890 | 3.120 | 8.555 |

SVR was selected before the test set was evaluated. KNN led on this test split, and its performance would need to be confirmed on an independent test set. The dataset contains simulations, and the test set covers three building geometries. Applying these results to real buildings would require validation on additional geometries and measured loads.

## Run the project

1. Clone the repository and install the Python dependencies.

   ```bash
   git clone https://github.com/Ahmed-Honorbound/DS_Final_Project.git
   cd DS_Final_Project
   python -m pip install notebook pandas numpy matplotlib scikit-learn openpyxl
   ```

2. Download `ENB2012_data.xlsx` into the repository root and convert it to the CSV expected by the notebooks. The repository ignores the dataset CSVs. [UCI Energy Efficiency dataset files](https://archive.ics.uci.edu/dataset/242/energy%2Befficiency)

   ```bash
   python -c "import pandas as pd; pd.read_excel('ENB2012_data.xlsx').to_csv('ENB2012_data.csv', index=False)"
   ```

3. Open the main notebook in Jupyter and run all cells.

   ```bash
   python -m notebook Building_Energy_Complete.ipynb
   ```

| Notebook | Contents |
| --- | --- |
| [Building_Energy_Complete.ipynb](Building_Energy_Complete.ipynb) | Complete workflow from raw data through exploratory analysis, modeling, and evaluation |
| [processing.ipynb](processing.ipynb) | Data preparation and exploratory analysis. Exports `ENB2012_data_cleaned.csv`. |
| [building_energy_combined.ipynb](building_energy_combined.ipynb) | Modeling and evaluation using the cleaned CSV from the processing notebook |

## Team

- **Miguel Perez** — Data sourcing and background research
- **Ahmed Cisse** — Data preparation and exploratory analysis
- **Muhammad Samad Khan** — Modeling and validation

## References

- Tsanas, A., & Xifara, A. (2012). *Energy Efficiency* [Dataset]. UCI Machine Learning Repository. [Dataset DOI](https://doi.org/10.24432/C51307)
- Tsanas, A., & Xifara, A. (2012). Accurate quantitative estimation of energy performance of residential buildings using statistical machine learning tools. *Energy and Buildings, 49*, 560–567. [Paper DOI](https://doi.org/10.1016/j.enbuild.2012.03.003)

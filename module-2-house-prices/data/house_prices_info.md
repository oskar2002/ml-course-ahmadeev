# Описание датасета House Prices

**Источник:** https://www.kaggle.com/c/house-prices-advanced-regression-techniques
**Город:** Ames, Iowa (США), продажи 2006–2010

## Структура

- Всего примеров в train: 1460
- Всего примеров в test: 1459
- Признаков: 79 (+ `Id` + целевая `SalePrice`)
- Числовых признаков: 37
- Категориальных признаков: 43
- Столбцов с пропусками: 19

## Целевая переменная SalePrice

- Среднее: $180,921
- Медиана: $163,000
- Минимум: $34,900, максимум: $755,000
- Асимметрия (skew): 1.88 — правосторонняя
- Эксцесс: 6.54
- После log1p: skew = 0.12

## Ключевые столбцы

| Столбец | Тип | Описание | Пропуски |
|---|---|---|---|| Id | int64 | 0 | 0.0% |
| LotFrontage | float64 | 259 | 17.7% |
| Neighborhood | str | 0 | 0.0% |
| OverallQual | int64 | 0 | 0.0% |
| YearBuilt | int64 | 0 | 0.0% |
| YearRemodAdd | int64 | 0 | 0.0% |
| TotalBsmtSF | int64 | 0 | 0.0% |
| GrLivArea | int64 | 0 | 0.0% |
| GarageCars | int64 | 0 | 0.0% |
| SalePrice | int64 | 0 | 0.0% |

## Пропуски

Пропуски в основном смысловые: `PoolQC`, `GarageType`, `BsmtQual` = NaN означают
«бассейна / гаража / подвала нет». Случайные пропуски — `LotFrontage` (17.7%),
`Electrical` (1 пропуск), `MasVnrArea`, `MasVnrType`.

## Полный список столбцов

| Столбец | Тип | Пропуски, шт | Пропуски, % |
|---|---|---|---|| Id | int64 | 0 | 0.0% |
| MSSubClass | int64 | 0 | 0.0% |
| MSZoning | str | 0 | 0.0% |
| LotFrontage | float64 | 259 | 17.7% |
| LotArea | int64 | 0 | 0.0% |
| Street | str | 0 | 0.0% |
| Alley | str | 1369 | 93.8% |
| LotShape | str | 0 | 0.0% |
| LandContour | str | 0 | 0.0% |
| Utilities | str | 0 | 0.0% |
| LotConfig | str | 0 | 0.0% |
| LandSlope | str | 0 | 0.0% |
| Neighborhood | str | 0 | 0.0% |
| Condition1 | str | 0 | 0.0% |
| Condition2 | str | 0 | 0.0% |
| BldgType | str | 0 | 0.0% |
| HouseStyle | str | 0 | 0.0% |
| OverallQual | int64 | 0 | 0.0% |
| OverallCond | int64 | 0 | 0.0% |
| YearBuilt | int64 | 0 | 0.0% |
| YearRemodAdd | int64 | 0 | 0.0% |
| RoofStyle | str | 0 | 0.0% |
| RoofMatl | str | 0 | 0.0% |
| Exterior1st | str | 0 | 0.0% |
| Exterior2nd | str | 0 | 0.0% |
| MasVnrType | str | 872 | 59.7% |
| MasVnrArea | float64 | 8 | 0.5% |
| ExterQual | str | 0 | 0.0% |
| ExterCond | str | 0 | 0.0% |
| Foundation | str | 0 | 0.0% |
| BsmtQual | str | 37 | 2.5% |
| BsmtCond | str | 37 | 2.5% |
| BsmtExposure | str | 38 | 2.6% |
| BsmtFinType1 | str | 37 | 2.5% |
| BsmtFinSF1 | int64 | 0 | 0.0% |
| BsmtFinType2 | str | 38 | 2.6% |
| BsmtFinSF2 | int64 | 0 | 0.0% |
| BsmtUnfSF | int64 | 0 | 0.0% |
| TotalBsmtSF | int64 | 0 | 0.0% |
| Heating | str | 0 | 0.0% |
| HeatingQC | str | 0 | 0.0% |
| CentralAir | str | 0 | 0.0% |
| Electrical | str | 1 | 0.1% |
| 1stFlrSF | int64 | 0 | 0.0% |
| 2ndFlrSF | int64 | 0 | 0.0% |
| LowQualFinSF | int64 | 0 | 0.0% |
| GrLivArea | int64 | 0 | 0.0% |
| BsmtFullBath | int64 | 0 | 0.0% |
| BsmtHalfBath | int64 | 0 | 0.0% |
| FullBath | int64 | 0 | 0.0% |
| HalfBath | int64 | 0 | 0.0% |
| BedroomAbvGr | int64 | 0 | 0.0% |
| KitchenAbvGr | int64 | 0 | 0.0% |
| KitchenQual | str | 0 | 0.0% |
| TotRmsAbvGrd | int64 | 0 | 0.0% |
| Functional | str | 0 | 0.0% |
| Fireplaces | int64 | 0 | 0.0% |
| FireplaceQu | str | 690 | 47.3% |
| GarageType | str | 81 | 5.5% |
| GarageYrBlt | float64 | 81 | 5.5% |
| GarageFinish | str | 81 | 5.5% |
| GarageCars | int64 | 0 | 0.0% |
| GarageArea | int64 | 0 | 0.0% |
| GarageQual | str | 81 | 5.5% |
| GarageCond | str | 81 | 5.5% |
| PavedDrive | str | 0 | 0.0% |
| WoodDeckSF | int64 | 0 | 0.0% |
| OpenPorchSF | int64 | 0 | 0.0% |
| EnclosedPorch | int64 | 0 | 0.0% |
| 3SsnPorch | int64 | 0 | 0.0% |
| ScreenPorch | int64 | 0 | 0.0% |
| PoolArea | int64 | 0 | 0.0% |
| PoolQC | str | 1453 | 99.5% |
| Fence | str | 1179 | 80.8% |
| MiscFeature | str | 1406 | 96.3% |
| MiscVal | int64 | 0 | 0.0% |
| MoSold | int64 | 0 | 0.0% |
| YrSold | int64 | 0 | 0.0% |
| SaleType | str | 0 | 0.0% |
| SaleCondition | str | 0 | 0.0% |
| SalePrice | int64 | 0 | 0.0% |

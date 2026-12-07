# 🏠 Module 2 — House Prices: предобработка и регрессия

| Поле | Значение |
|---|---|
| **Автор** | Ахмадеев А. Р. |
| **Группа** | АСОиУбз 23-2 |
| **Дисциплина** | Машинное обучение и искусственный интеллект |
| **Дата обучения моделей** | 2026-12-07 |
| **Репозиторий** | <https://github.com/oskar2002/ml-course-ahmadeev> |

## 📊 Результаты

| Модель | RMSE (log) | MAE (log) | R² | RMSE ($) | MAE ($) |
|---|---|---|---|---|---|
| Linear Regression | 0.1275 | 0.0881 | 0.9036 | $21 351 | $14 951 |
| Ridge | 0.1210 | 0.0857 | 0.9131 | $21 206 | $14 800 |
| Lasso | 0.1130 | 0.0796 | 0.9242 | $19 053 | $13 535 |
| ElasticNet | 0.1170 | 0.0826 | 0.9188 | $20 062 | $14 138 |
| XGBoost | 0.1179 | 0.0805 | 0.9176 | $18 989 | $13 747 |

**Лучшая модель:** Lasso — R² **0.9242**, RMSE **$19 053**,
MAE **$13 535**.

**Датасет:** [House Prices — Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques)
(1460 домов в train, 1459 в test, 79 признаков; целевая `SalePrice`, обучение на `log1p(SalePrice)`).

## 🚀 Быстрый старт

```bash
# склонировать репозиторий и перейти в него
git clone https://github.com/oskar2002/ml-course-ahmadeev.git
cd ml-course-ahmadeev

# создать окружение и поставить зависимости
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r module-2-house-prices/requirements.txt

jupyter lab                    # открыть module-2-house-prices/notebook.ipynb
```

Инференс без переобучения:

```python
import joblib, json

model = joblib.load('module-2-house-prices/models/best_model.pkl')
scaler = joblib.load('module-2-house-prices/models/scaler.pkl')
feature_cols = json.load(open('module-2-house-prices/models/feature_cols.json', encoding='utf-8'))

# дальше — predict_price(...) из ноутбука, раздел 9
# для линейных моделей use_scaling=True, для XGBoost — False
```

## 📁 Структура

```
module-2-house-prices/
├── README.md                     ← этот файл
├── notebook.ipynb                ← полный отчёт (14 разделов)
├── requirements.txt              ← зависимости
├── data/
│   ├── train.csv
│   ├── test.csv
│   ├── sample_submission.csv
│   ├── data_description.txt      ← описание признаков от Kaggle
│   └── house_prices_info.md      ← описание датасета из ноутбука
├── models/
│   ├── lr_model.pkl
│   ├── ridge_model.pkl
│   ├── lasso_model.pkl
│   ├── enet_model.pkl
│   ├── xgb_model.pkl
│   ├── best_model.pkl
│   ├── scaler.pkl
│   ├── feature_cols.json
│   ├── raw_defaults.json
│   └── metrics.json
└── examples/
    ├── eda_plots.png
    ├── predictions_scatter.png
    ├── residuals.png
    ├── ridge_coefficients.png
    └── xgb_importance.png
```

## 📝 Что внутри ноутбука

1. Титульный лист
2. Введение (постановка задачи регрессии, метрики, цели)
3. Теоретическая часть (регрессия, пропуски, регуляризация, логарифмирование, метрики)
4. Описание данных
5. Подготовка данных и EDA (6 графиков, пропуски по типам, выбросы, log1p, feature engineering, кодирование)
6. Построение и обучение моделей (LR, Ridge, Lasso, ElasticNet + XGBoost)
7. Оценка качества (RMSE/MAE/R² в логарифмах и долларах, график предсказаний, остатки)
8. Интерпретация (коэффициенты Ridge, отбор признаков Lasso, важность XGBoost, инсайты)
9. Функция предсказания `predict_price()` + 5 примеров
10. Сохранение моделей (`joblib`) и метаданных (`json`)
11. Загрузка модели из репозитория и проверка инференса
12. Выводы
13. Источники
14. Приложение (полный код + `requirements.txt`)

# 📉 Module 3 — Customer Churn: ансамблевые методы

| Поле | Значение |
|---|---|
| **Автор** | Ахмадеев А. Р. |
| **Группа** | АСОиУбз 23-2 |
| **Дисциплина** | Машинное обучение и искусственный интеллект |
| **Дата обучения моделей** | 2026-12-09 |
| **Репозиторий** | <https://github.com/oskar2002/ml-course-ahmadeev> |

## 📊 Результаты

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC | Время, с |
|---|---|---|---|---|---|---|
| Random Forest | 0.7686 | 0.5453 | 0.7727 | 0.6394 | 0.8404 | 0.29 |
| XGBoost | 0.7622 | 0.5367 | 0.7620 | 0.6298 | 0.8374 | 0.34 |
| LightGBM | 0.7594 | 0.5337 | 0.7406 | 0.6204 | 0.8335 | 0.19 |
| CatBoost | 0.7509 | 0.5212 | 0.7567 | 0.6172 | 0.8395 | 1.10 |
| **LightGBM (Optuna)** | — | — | — | 0.6223 | 0.8457 | 0.16 |

**Лучшая модель:** LightGBM с гиперпараметрами Optuna — ROC-AUC **0.8457**,
F1 **0.6223** (baseline LightGBM: 0.8335).

**Датасет:** [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
(7043 клиента, 19 признаков; отток 26.5%).

## 🔬 Optuna и SHAP

* Байесовская оптимизация: **30 триалов**, 5-фолдовая CV по ROC-AUC,
  лучший CV ROC-AUC = 0.8487.
* Интерпретация через SHAP: summary, bar, waterfall для самого рискованного клиента, dependence.
* Бонус: калибровка вероятностей (Brier 0.1636 →
  0.1347).

## 🚀 Быстрый старт

```bash
git clone https://github.com/oskar2002/ml-course-ahmadeev.git
cd ml-course-ahmadeev

python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r module-3-churn/requirements.txt

jupyter lab                    # открыть module-3-churn/notebook.ipynb
```

Инференс без переобучения:

```python
import joblib, json, requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/oskar2002/ml-course-ahmadeev/main/module-3-churn"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/best_model.pkl").content))
feature_cols = requests.get(f"{BASE_URL}/models/feature_cols.json").json()
encoders = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/label_encoders.pkl").content))
```

## 📁 Структура

```
module-3-churn/
├── README.md                     ← этот файл
├── notebook.ipynb                ← полный отчёт (14 разделов)
├── requirements.txt              ← зависимости
├── data/
│   ├── telco_churn.csv
│   └── churn_info.md
├── models/
│   ├── rf_model.pkl
│   ├── xgb_model.pkl
│   ├── lgbm_model.pkl
│   ├── cat_model.pkl
│   ├── best_model.pkl            ← LightGBM (Optuna)
│   ├── scaler.pkl
│   ├── label_encoders.pkl
│   ├── feature_cols.json
│   └── metrics.json
└── examples/
    ├── eda_plots.png
    ├── feature_importance.png
    ├── roc_curves.png
    ├── shap_summary.png
    ├── shap_bar.png
    ├── shap_waterfall.png
    └── shap_dependence.png
```

## 📝 Что внутри ноутбука

1. Титульный лист
2. Введение
3. Теоретическая часть (bagging/boosting, RF, XGB/LGBM/CatBoost, Optuna, SHAP)
4. Описание данных
5. Подготовка и EDA (6 графиков, пропуски, feature engineering, кодирование)
6. Обучение 4 ансамблей + время
7. Оценка качества (5 метрик, матрица ошибок, ROC-кривые, переобучение)
8. Интерпретация и бизнес-инсайты
9. Optuna (30 триалов) + калибровка вероятностей
10. SHAP (summary, bar, waterfall, dependence)
11. Сохранение моделей и метаданных
12. Загрузка модели из репозитория
13. Выводы
14. Источники и приложение (полный код + requirements)

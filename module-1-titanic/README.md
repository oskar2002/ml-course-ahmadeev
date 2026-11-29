# 🚢 Module 1 — Titanic: EDA + бинарная классификация

| Поле | Значение |
|---|---|
| **Автор** | Ахмадеев А. Р. |
| **Группа** | АСОиУбз 23-2 |
| **Дисциплина** | Машинное обучение и искусственный интеллект |
| **Дата обучения моделей** | 2026-11-29 |
| **Репозиторий** | <https://github.com/oskar2002/ml-course-ahmadeev> |

## 📊 Результаты

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC | Время, с |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.8101 | 0.7778 | 0.7101 | 0.7424 | 0.8433 | 0.006 |
| Decision Tree | 0.7765 | 0.6986 | 0.7391 | 0.7183 | 0.8162 | 0.003 |
| Random Forest | 0.7821 | 0.7500 | 0.6522 | 0.6977 | 0.8370 | 0.503 |

**Лучшая модель:** Logistic Regression — ROC-AUC **0.8433**, F1 **0.7424**.

**Датасет:** [Titanic — Machine Learning from Disaster](https://www.kaggle.com/c/titanic)
(891 строка в train, 418 в test, 11 признаков + целевая `Survived`).

## 🚀 Быстрый старт

```bash
# склонировать репозиторий и перейти в него
git clone https://github.com/oskar2002/ml-course-ahmadeev.git
cd ml-course-ahmadeev

# создать окружение и поставить зависимости
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r module-1-titanic/requirements.txt

jupyter lab                    # открыть module-1-titanic/notebook.ipynb
```

Инференс без переобучения:

```python
import joblib, json

model = joblib.load('module-1-titanic/models/lr_model.pkl')
scaler = joblib.load('module-1-titanic/models/scaler.pkl')
le_sex = joblib.load('module-1-titanic/models/le_sex.pkl')
feature_cols = json.load(open('module-1-titanic/models/feature_cols.json', encoding='utf-8'))

# дальше — predict_passenger(...) из ноутбука, раздел 9
```

## 📁 Структура

```
module-1-titanic/
├── README.md                 ← этот файл
├── notebook.ipynb            ← полный отчёт (14 разделов)
├── requirements.txt          ← зависимости
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── titanic_info.md       ← описание датасета
├── models/
│   ├── lr_model.pkl
│   ├── dt_model.pkl
│   ├── rf_model.pkl
│   ├── scaler.pkl
│   ├── le_sex.pkl
│   ├── feature_cols.json
│   └── metrics.json
└── examples/
    ├── eda_plots.png
    ├── missing_values.png
    ├── confusion_matrices.png
    ├── roc_curves.png
    ├── lr_coefficients.png
    └── feature_importance.png
```

## 📝 Что внутри ноутбука

1. Титульный лист
2. Введение (постановка задачи, метрики, цели)
3. Теоретическая часть (EDA, пропуски, кодирование, масштабирование, метрики)
4. Описание данных
5. Подготовка данных и EDA (6 визуализаций, обработка пропусков, feature engineering)
6. Построение и обучение моделей (LR, DT + Random Forest как бонус)
7. Оценка качества (5 метрик, матрицы ошибок, ROC-кривые, проверка переобучения)
8. Интерпретация (коэффициенты LR, важность признаков, бизнес-инсайты)
9. Функция предсказания `predict_passenger()` + 5 примеров
10. Сохранение моделей (`joblib`) и метаданных (`json`)
11. Загрузка модели и проверка инференса
12. Выводы
13. Источники
14. Приложение (полный код + `requirements.txt`)

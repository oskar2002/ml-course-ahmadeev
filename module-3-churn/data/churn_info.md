# Описание датасета Telco Customer Churn

**Источник:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn

## Структура

- Всего записей: 7043
- Признаков: 19 (+ `customerID` + целевая `Churn`)
- Числовых признаков: 2 (`tenure`, `MonthlyCharges`, `TotalCharges`, `SeniorCitizen`)
- Категориальных признаков: 17

## Распределение классов

- No (остался): 5174 (73.5%)
- Yes (ушёл): 1869 (26.5%)
- Дисбаланс умеренный (примерно 1 : 2.8)

## Ключевые столбцы

| Столбец | Тип | Описание | Пропуски |
|---|---|---|---|
| customerID | строка | Уникальный ID клиента (в модель не идёт) | 0 |
| gender | строка | Пол | 0 |
| SeniorCitizen | int (0/1) | Пенсионер | 0 |
| tenure | int | Месяцев с компанией | 0 |
| MonthlyCharges | float | Ежемесячная плата | 0 |
| TotalCharges | строка -> float | Общая сумма платежей | 11 пустых строк |
| Contract | строка | Тип контракта | 0 |
| InternetService | строка | Тип интернета | 0 |
| Churn | строка | **Целевая**: Yes/No | 0 |

## Группы признаков

- **Демографические (4):** gender, SeniorCitizen, Partner, Dependents
- **Услуги (9):** PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup,
  DeviceProtection, TechSupport, StreamingTV, StreamingMovies
- **Аккаунт (6):** Contract, PaperlessBilling, PaymentMethod, MonthlyCharges, TotalCharges, tenure

## Пропуски

Явных `NaN` в файле нет, но `TotalCharges` хранится строкой и содержит 11 пустых
значений — это клиенты с `tenure = 0` (ещё не заплатили ни разу). После `pd.to_numeric(errors='coerce')`
они становятся `NaN` и заполняются медианой.

## Полный список столбцов

| Столбец | Тип | Пропуски |
|---|---|---|
| customerID | str | 0 (0.0%) |
| gender | str | 0 (0.0%) |
| SeniorCitizen | int64 | 0 (0.0%) |
| Partner | str | 0 (0.0%) |
| Dependents | str | 0 (0.0%) |
| tenure | int64 | 0 (0.0%) |
| PhoneService | str | 0 (0.0%) |
| MultipleLines | str | 0 (0.0%) |
| InternetService | str | 0 (0.0%) |
| OnlineSecurity | str | 0 (0.0%) |
| OnlineBackup | str | 0 (0.0%) |
| DeviceProtection | str | 0 (0.0%) |
| TechSupport | str | 0 (0.0%) |
| StreamingTV | str | 0 (0.0%) |
| StreamingMovies | str | 0 (0.0%) |
| Contract | str | 0 (0.0%) |
| PaperlessBilling | str | 0 (0.0%) |
| PaymentMethod | str | 0 (0.0%) |
| MonthlyCharges | float64 | 0 (0.0%) |
| TotalCharges | str | 0 (0.0%) |
| Churn | str | 0 (0.0%) |

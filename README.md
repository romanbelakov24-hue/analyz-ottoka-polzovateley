# Churn Analysis — Telco Customer Churn

Пет-проект на классическом датасете [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
(Kaggle, IBM Sample Data). Хотел прокачать связку, которая реально нужна в
product/growth-аналитике: почистить сырые данные, разложить отток по сегментам
и построить когортный retention — а не просто нарисовать пару графиков.

## Что сделано

- очистка данных: `TotalCharges` приводится из строки в число, разобрано, откуда
  берутся пропуски (спойлер: новые клиенты без истории платежей), проверены дубли;
- churn rate в разрезе сегментов — тип контракта, способ оплаты, интернет-услуга,
  доп. сервисы (Security/TechSupport/Streaming и т.д.), демография;
- когортная таблица retention по месяцам жизни клиента + heatmap;
- отдельно — кривая удержания по всей базе;
- в конце ноутбука — выводы и гипотезы, собранные по факту вычисленных цифр, а не
  придуманные заранее.

Про датасет отдельно стоит сказать: реальных дат подключения там нет, только
`tenure` (сколько месяцев клиент уже с компанией). Как я выкрутился с когортами
в отсутствие дат — описано прямо в ноутбуке перед соответствующей ячейкой, там же
честно указаны ограничения такого подхода.

## Структура

```
pet project/
├── data/
│   ├── raw/            # сюда кладётся CSV с Kaggle, в git не попадает
│   └── processed/
├── notebooks/
│   └── churn_analysis.ipynb
├── reports/
│   └── figures/        # .png графики, сохраняются при прогоне ноутбука
├── requirements.txt
├── .gitignore
└── README.md
```

## Ключевые цифры

Заполню после очередного полного прогона на актуальном CSV (раздел "Что получилось
в итоге" в ноутбуке считает всё это автоматически):

- общий churn rate: `XX.X%`
- худший сегмент по контракту / способу оплаты: `...`
- retention когорт на 1 / 6 / 12 месяц: `XX% / XX% / XX%`

## Как запустить

```bash
git clone <your-repo-url>
cd "pet project"

python -m venv .venv
.venv\Scripts\activate      # на Windows
# source .venv/bin/activate  # на macOS/Linux

pip install -r requirements.txt
```

Дальше нужно скачать сам датасет с Kaggle (аккаунт бесплатный) и положить файл сюда:

```
data/raw/WA_Fn-UseC_-Telco-Customer-Churn.csv
```

и запустить ноутбук:

```bash
jupyter notebook notebooks/churn_analysis.ipynb
```

Run All — графики сохранятся в `reports/figures/`.

## Что можно докрутить дальше

- предиктивную модель churn (logreg / gradient boosting) с интерпретацией через SHAP;
- нормальный когортный анализ, если найти датасет с реальными датами событий
  (например, e-commerce events на Kaggle) — там псевдо-даты уже не понадобятся;
- дашборд поверх этих метрик (Streamlit хватит за глаза).

## Стек

Python, pandas, numpy, matplotlib, seaborn, Jupyter.

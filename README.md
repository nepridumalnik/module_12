# ML-сервис кредитного скоринга

Проект реализует вариант 3 из задания: REST-сервис на классическом ML. Сервис оценивает заявку на кредит и возвращает класс решения: `1` - одобрить, `0` - отказать.

Модель обучается локально на синтетическом датасете из папки `data/`. Платные API и внешние загрузки моделей не нужны.

## Структура

- `app/main.py` - создание FastAPI-приложения, загрузка модели, логирование запросов.
- `app/api/routes.py` - эндпоинты `/health` и `/predict`.
- `app/models/schemas.py` - Pydantic-схемы для валидации запроса и ответа.
- `app/utils/model_service.py` - генерация датасета, обучение, загрузка артефактов, предсказание.
- `data/` - обучающий CSV-файл.
- `artifacts/` - сохраненная модель и метаданные.

При старте сервис ищет `artifacts/credit_risk_model.joblib`. Если файла нет, он создает `data/sample_customers.csv`, обучает `RandomForestClassifier` и сохраняет артефакты.

## Запуск

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Документация API:

```text
http://127.0.0.1:8012/docs
```

Для Windows есть готовые скрипты:

```bat
install_deps.bat
run_rest.bat
curl_predict.bat
```

## Проверка статуса

```bash
curl http://127.0.0.1:8012/health
```

Ответ:

```json
{"status":"ok"}
```

## Запрос скоринга

```bash
curl -X POST http://127.0.0.1:8012/predict \
  -H "Content-Type: application/json" \
  -d '{
    "age": 34,
    "annual_income": 82000,
    "loan_amount": 18000,
    "credit_score": 735,
    "employment_years": 6,
    "existing_debt": 12000
  }'
```

Пример ответа:

```json
{
  "class": 1,
  "decision": "одобрить",
  "probability_approved": 0.7344,
  "probability_risk": 0.2656,
  "decision_threshold": 0.5,
  "features": {
    "age": 34.0,
    "annual_income": 82000.0,
    "loan_amount": 18000.0,
    "credit_score": 735.0,
    "employment_years": 6.0,
    "existing_debt": 12000.0,
    "debt_to_income": 0.1463,
    "loan_to_income": 0.2195
  }
}
```

## Валидация

Сервис проверяет:

- `age` от 18 до 100;
- `annual_income` от 0 до 1 000 000;
- `loan_amount` больше 0 и не больше 500 000;
- `credit_score` от 300 до 850;
- `employment_years` от 0 до 60;
- `existing_debt` от 0 до 1 000 000.

Некорректные запросы возвращают HTTP `422` с деталями Pydantic. Ошибки модели возвращают понятный HTTP-ответ.

## Ограничения

- Датасет синтетический, только для учебной демонстрации.
- Ответ модели нельзя использовать для реальных кредитных решений.
- Авторизации и постоянной базы данных нет.
- Переобучение запускается только при отсутствии артефактов.

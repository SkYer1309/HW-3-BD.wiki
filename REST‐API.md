# REST API Documentation

## Base URL

http://localhost:8080


---

## Рекомендации

### GET /recommendation/{userId}

Получить персонализированные рекомендации для пользователя.

**Path Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| userId | UUID | Yes | Идентификатор пользователя |

**Responses:**

`200 OK`
```json
{
  "user_id": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": [
    {
      "id": "59efc529-2fff-412f-baff-98ccf7402915",
      "name": "Top Saving",
      "text": "Накопительный счёт с повышенной ставкой"
    }
  ]
}

404 Not Found — пользователь не найден.

Правила
POST /rule
Создать новое динамическое правило.
Request Body:

{
  "product_name": "Дебетовая карта Premium",
  "product_id": "12345678-1234-1234-1234-123456789012",
  "product_text": "Специальное предложение для вас",
  "rule": [
    {
      "query": "USER_OF",
      "arguments": ["DEBIT"],
      "negate": false
    }
  ]
}

{
  "product_name": "Дебетовая карта Premium",
  "product_id": "12345678-1234-1234-1234-123456789012",
  "product_text": "Специальное предложение для вас",
  "rule": [
    {
      "query": "USER_OF",
      "arguments": ["DEBIT"],
      "negate": false
    }
  ]
}

GET /rule
Получить список всех динамических правил.
Responses:

{
  "data": [
    {
      "id": "...",
      "product_name": "...",
      "product_id": "...",
      "product_text": "...",
      "rule": [...]
    }
  ]
}

DELETE /rule/{id}
Удалить правило по ID. Статистика удаляется каскадно.
Path Parameters:

<html>
<body>
<!--StartFragment-->
Name | Type | Required
-- | -- | --
id | UUID | Yes

<!--EndFragment-->
</body>
</html>

GET /rule/stats
Получить статистику срабатываний всех правил.
Responses:

{
  "stats": [
    {
      "rule_id": "59efc529-2fff-412f-baff-98ccf7402915",
      "count": 3
    }
  ]
}

Management
POST /management/clear-caches
Сбросить все кеши приложения.
Responses: 200 OK (пустое тело).

GET /management/info
Получить информацию о сервисе.
Responses:

{
  "name": "recommendation-service",
  "version": "0.0.1-SNAPSHOT"
}

Test (для разработки)
GET /test/recommend-by-username/{username}
Тестовый эндпоинт для проверки логики бота без Telegram.
Responses:

{
  "firstName": "Rolf",
  "lastName": "Bogisich",
  "message": "Здравствуйте Rolf Bogisich\nНовые продукты для вас:\n  • Top Saving\n"
}

Или при отсутствии пользователя:

{
  "message": "Пользователь не найден",
  "found": 0
}


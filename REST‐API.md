# REST API Documentation

## Base URL

`http://localhost:8080`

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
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
<pre><code class="language-json">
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
</code></pre>

`404 Not Found` — пользователь не найден.

---

## Правила

### POST /rule

Создать новое динамическое правило.

**Request Body:**
<pre><code class="language-json">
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
</code></pre>

**Responses:** `200 OK` с созданным правилом.

---

### GET /rule

Получить список всех динамических правил.

**Responses:**
<pre><code class="language-json">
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
</code></pre>

---

### DELETE /rule/{id}

Удалить правило по ID. Статистика удаляется каскадно.

**Path Parameters:**

| Name | Type | Required |
|------|------|----------|
| id | UUID | Yes |

**Responses:** `204 No Content`.

---

### GET /rule/stats

Получить статистику срабатываний всех правил.

**Responses:**
<pre><code class="language-json">
{
  "stats": [
    {
      "rule_id": "59efc529-2fff-412f-baff-98ccf7402915",
      "count": 3
    }
  ]
}
</code></pre>

---

## Management

### POST /management/clear-caches

Сбросить все кеши приложения.

**Responses:** `200 OK` (пустое тело).

---

### GET /management/info

Получить информацию о сервисе.

**Responses:**
<pre><code class="language-json">
{
  "name": "recommendation-service",
  "version": "0.0.1-SNAPSHOT"
}
</code></pre>

---

## Test (для разработки)

### GET /test/recommend-by-username/{username}

Тестовый эндпоинт для проверки логики бота без Telegram.

**Responses:**
<pre><code class="language-json">
{
  "firstName": "Rolf",
  "lastName": "Bogisich",
  "message": "Здравствуйте Rolf Bogisich\nНовые продукты для вас:\n  • Top Saving\n"
}
</code></pre>

Или при отсутствии пользователя:

<pre><code class="language-json">
{
  "message": "Пользователь не найден",
  "found": 0
}
</code></pre>
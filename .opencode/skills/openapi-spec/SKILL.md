---
name: openapi-spec
description: "Создание и ревью OpenAPI 3.1 спецификаций: ресурсы, операции, схемы, ошибки, пагинация, идемпотентность, безопасность, примеры. Используй при запросах OpenAPI, Swagger, «спецификация API», «описание эндпоинтов»."
---

# OpenAPI 3.1

Применяй этот skill для проектирования и проверки REST API.

## Порядок работы

1. Определи ресурсы и операции, а не RPC-вызовы.
2. Зафиксируй соглашения: версионирование, формат ID, деньги, время,
   пагинация, ошибки, идемпотентность.
3. Опиши security schemes и scopes.
4. Для каждой операции задай параметры, тело, ответы и коды ошибок.
5. Вынеси повторяемые схемы в `components`.
6. Добавь примеры запросов и ответов.
7. Проверь спецификацию линтером и контрактными тестами.

## Обязательные соглашения

- Base URL: `https://api.example.com/v1`.
- Content-Type: `application/json; charset=utf-8`.
- Время: RFC 3339, UTC.
- Деньги: `{ "amount": 1990, "currency": "RUB" }`, минорные единицы.
- ID: префиксные ULID (`pay_`, `ref_`).
- Ошибки: `application/problem+json` с `type`, `title`, `status`, `code`,
  `detail`, `request_id`.
- Идемпотентность: заголовок `Idempotency-Key` для POST/PUT/PATCH.
- Пагинация: cursor-based (`limit`, `starting_after`, `has_more`).

## Структура спецификации

```yaml
openapi: 3.1.0
info:
  title: Payment API
  version: 1.0.0
servers:
  - url: https://api.example.com/v1
security:
  - bearerAuth: []
paths:
  /payments:
    post:
      operationId: createPayment
      summary: Создать платёж
      parameters:
        - $ref: '#/components/parameters/IdempotencyKey'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreatePaymentRequest'
      responses:
        '201':
          description: Платёж создан
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Payment'
        '422':
          $ref: '#/components/responses/ValidationError'
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
```

## Чек-лист ревью

- [ ] У каждой операции есть `operationId`, `summary`, `tags`.
- [ ] Все ответы, включая ошибки, описаны схемами.
- [ ] Нет `additionalProperties: true` без обоснования.
- [ ] Схемы не дублируются, используются `$ref`.
- [ ] Указаны ограничения: minLength, maxLength, minimum, pattern, enum.
- [ ] Примеры валидны и не содержат секретов.
- [ ] Описаны 401, 403, 404, 409, 422, 429, 5xx.
- [ ] Для списков описана пагинация.
- [ ] Для мутирующих операций описана идемпотентность.
- [ ] Спецификация проходит линтер без ошибок.

## Формат сохранения

Сохраняй результат в `requirements/<название>_openapi.yaml`.
В ответе дополнительно перечисли открытые вопросы и решения по контракту.

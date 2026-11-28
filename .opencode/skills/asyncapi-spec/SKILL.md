---
name: asyncapi-spec
description: "Создание и ревью AsyncAPI 3.0 спецификаций: каналы, операции, сообщения, схемы, correlationId, гарантии доставки, ретраи, DLQ. Используй при запросах AsyncAPI, «асинхронный API», Kafka, RabbitMQ, очереди, события, вебхуки."
---

# AsyncAPI 3.0

Применяй этот skill для описания событийных и асинхронных интеграций.

## Порядок работы

1. Определи назначение канала и тип взаимодействия (pub/sub, queue).
2. Опиши сообщения, их назначение и жизненный цикл.
3. Задай схемы payload и заголовков.
4. Определи correlationId для связывания событий.
5. Зафиксируй гарантии доставки: at-most-once, at-least-once,
   exactly-once (если реально достижимо).
6. Опиши ретраи, backoff, DLQ и идемпотентность потребителя.
7. Укажи формат сериализации и версионирование схем.
8. Проверь совместимость схем и контрактными тестами.

## Обязательные элементы

- `info` с версией и владельцем.
- `servers` с протоколом (kafka, amqp, mqtt, ws).
- `channels` с адресом и параметрами.
- `operations` с `action: send | receive`.
- `messages` с payload, headers, contentType.
- `components.schemas` и переиспользуемые сообщения.
- `correlationId` и ключ партиционирования.
- Политика ретраев, DLQ и порядок обработки.
- Security scheme и права на топик.

## Шаблон

```yaml
asyncapi: 3.0.0
info:
  title: Payment Events
  version: 1.0.0
servers:
  production:
    host: kafka.example.com:9092
    protocol: kafka-secure
    security:
      - $ref: '#/components/securitySchemes/saslScram'
channels:
  paymentEvents:
    address: payments.events.v1
    messages:
      paymentSucceeded:
        $ref: '#/components/messages/PaymentSucceeded'
operations:
  publishPaymentEvent:
    action: send
    channel:
      $ref: '#/channels/paymentEvents'
components:
  messages:
    PaymentSucceeded:
      name: PaymentSucceeded
      contentType: application/json
      payload:
        $ref: '#/components/schemas/PaymentSucceededPayload'
      correlationId:
        location: $message.header#/correlation_id
```

## Чек-лист ревью

- [ ] У каждого сообщения есть владелец и версия.
- [ ] Схемы обратно совместимы или описана миграция.
- [ ] Указаны гарантии доставки и поведение при дублях.
- [ ] Описаны retry, backoff, DLQ и алерты.
- [ ] Задан correlationId и ключ партиционирования.
- [ ] Нет персональных данных и секретов в payload без необходимости.
- [ ] Указаны права доступа к топикам.
- [ ] Есть примеры сообщений.

## Формат сохранения

Сохраняй результат в `requirements/<название>_asyncapi.yaml`.
В ответе перечисли риски доставки и открытые вопросы.

# API

[English](API)

Полный контракт - `ApiDesign/ClinicService.yaml` (OpenAPI 3). Запущенное API отдаёт то же описание по адресу `/openapi/v1.yaml` и интерактивный справочник по адресу `/scalar`.

## Соглашения

- JSON в camelCase; enum - **строки в PascalCase** (`"InProgress"`, `"AtWork"`); значения `null` не передаются.
- Даты - ISO 8601 со смещением.
- Ошибки: `{ "code": 422, "message": "..." }` с соответствующим HTTP-статусом.
- У каждого ресурса одинаковый набор методов:

| Метод | Путь | Назначение |
|---|---|---|
| GET | `/<ресурс>` | Список: `{ "data": [...] }` |
| POST | `/<ресурс>` | Создание |
| POST | `/<ресурс>/filter` | Отфильтрованный список: `{ "items": [...] }` |
| GET | `/<ресурс>/{id}` | По `Id` |
| PUT | `/<ресурс>/{id}` | Обновление (создаёт новую версию) |
| DELETE | `/<ресурс>/{id}` | Мягкое удаление |
| POST | `/<ресурс>/{entityId}/restore` | Восстановление удалённого объекта |

Ресурсы: `patients`, `medical-cards`, `policies`, `insurance-providers`, `doctors`, `specialisations`, `diagnoses`, `card-notes`, `appointments`, `schedules`, `persons` (администраторы).

## Фильтрация

Тело `/filter` - массив условий `[поле, операция, значение]`, соединённых `"And"` / `"Or"`. Параметры запроса: `takeCount`, `sortBy`, `sortDesc`.

```json
[
  ["doctor", "Equal", "b1f699da-bf53-40e7-919f-44334e662f33"],
  "And",
  ["status", "AnyOf", ["Pending", "Confirmed", "InProgress"]],
  "And",
  ["appointmentDateTime", "GreaterThanOrEqual", "2026-10-17T12:00:00Z"]
]
```

Операции: `Equal`, `Contains`, `GreaterThan`, `GreaterThanOrEqual`, `LessThan`, `LessThanOrEqual`, `AnyOf`. Имена полей не зависят от регистра.

## Эндпоинты аутентификации

| Эндпоинт | Назначение |
|---|---|
| `POST /auth/login` | Вход. 200 с токенами, 401 неверные данные или код, **428** требуется смена пароля |
| `POST /auth/change-password` | Замена начального пароля |
| `POST /auth/refresh`, `POST /auth/logout` | Обновление или отзыв refresh-токена |
| `GET /auth/2fa/status`, `POST /auth/2fa/setup`, `/confirm`, `/disable` | Настройка двухфакторной аутентификации у текущего пользователя |
| `PUT /doctors/{id}/two-factor` | Администратор включает или отключает двухфакторную аутентификацию у врача |
| `GET /health` | `{ status, version, timestamp }` |

## Записи в медицинской карте

`POST /card-notes` создаёт запись и в том же запросе может создать диагнозы:

```json
{
  "medicalCard": "<entityId карты>",
  "doctor": "<id врача>",
  "dateNote": "2026-10-17T12:30:00Z",
  "patientsComplaints": "Головная боль по вечерам",
  "diagnoses": ["<entityId существующего диагноза>"],
  "newDiagnoses": [{ "icdCode": "E78.5", "name": "Hyperlipidemia, unspecified" }]
}
```

Новые диагнозы добавляются в список `diagnoses` медицинской карты. Диагноз с тем же кодом МКБ, который в карте уже есть, используется повторно.

# Архитектура

[English](Architecture)

## Проекты

| Проект | Роль |
|---|---|
| `WS_ClinicService` | Web API: контроллеры, обработчики MediatR, валидаторы, маппинг, аутентификация |
| `ClinicServiceBase` | Контракты: DTO, интерфейсы репозиториев, исключения |
| `ClinicServiceContext` | Доменные сущности и перечисления |
| `ClinicServiceDAL` | Доступ к данным на EF Core: контексты для SQLite, SQL Server и PostgreSQL, репозитории, миграции |
| `ClinicServiceDBTools` | Консольная утилита подготовки БД |
| `CSFrontEnd` | Приложение Angular (standalone-компоненты, Angular Material) |

У всех проектов бэкенда одна версия (`<Version>` в каждом `.csproj`); её отдаёт `GET /health` и документ OpenAPI.

## Путь запроса

```
HTTP -> Контроллер -> запрос MediatR -> Обработчик -> Unit of work -> Репозиторий -> EF Core -> БД
                       FluentValidation (фильтр)       AutoMapper (сущность <-> DTO)
```

Контроллеры тонкие: собирают объект запроса и передают его в MediatR. Логика лежит в обработчиках. Валидация выполняется в фильтре действий; ошибки превращаются в единый `ErrorResponse` через middleware и фильтр исключений.

## Версионируемые данные (снимки)

Большинство сущностей - *снимки*: пациент, медицинская карта, полис, страховая компания, специализация, диагноз, приём, пользователь и запись в карте. У снимка есть:

| Поле | Смысл |
|---|---|
| `Id` | Идентификатор этой версии |
| `EntityId` | Идентификатор объекта реального мира, одинаковый у всех версий |
| `Version`, `ValidFrom`, `ValidTo` | Номер версии и интервал действия |
| `IsCurrent`, `IsDeleted` | Признак текущей версии и признак мягкого удаления |

Обновление никогда не меняет строку: текущая версия закрывается и создаётся новая. Удаление только помечает строку. `POST /<ресурс>/{entityId}/restore` возвращает удалённый объект. Глобальный фильтр запросов отдаёт в обычных запросах только текущие неудалённые строки.

**Ссылки между сущностями** используют `EntityId` (карта ссылается на пациента, запись - на карту и диагнозы). Приёмы, диагнозы и записи ссылаются на врача по его `Id`; см. [известные ограничения](Development-RU#известные-ограничения).

## Основные сущности

```
Patient 1---* MedicalCard *---0..1 Policy *---1 InsuranceProvider
MedicalCard 1---* Diagnosis
MedicalCard 1---* CardNote *---* Diagnosis
Doctor *---* Specialisation
Doctor 1---* Appointment *---1 Patient
Doctor 1---1 Schedule (список приёмов)
Person (Administrator | Doctor) 1---1 AccountSecurityState
```

Полная диаграмма - в `UML/Clinic.ncp`.

## Статусы приёма

`Pending`, `Confirmed`, `Cancelled`, `Completed`, `Rescheduled`, `InProgress`. Врач переводит приём из *Pending/Confirmed* в *InProgress*, затем в *Completed*.

## Фронтенд

- Standalone-компоненты, лениво загружаемые маршруты, сигналы.
- `AuthService` хранит текущего пользователя (разбирается из access-токена), `authInterceptor` добавляет bearer-токен и один раз обновляет его при 401.
- Охранники маршрутов: `authGuard`, `adminGuard`, `doctorGuard`.
- Значения enum в `core/models/enums.ts` совпадают с тем, что отправляет API (строки в PascalCase).
- Версия берётся из `package.json`.

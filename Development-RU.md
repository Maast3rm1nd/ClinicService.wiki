# Разработка

[English](Development)

## Сборка и запуск

```bash
dotnet build CSBackEnd/CSBackEnd.slnx
cd CSFrontEnd && npm install && npx ng build
```

## Версии

Бэкенд: меняйте `<Version>` в каждом `.csproj` (`WS_ClinicService`, `ClinicServiceBase`, `ClinicServiceContext`, `ClinicServiceDAL`, `ClinicServiceDBTools`). Фронтенд: `version` в `package.json` (и корневые записи `package-lock.json`). API сообщает версию в `GET /health`, в `info.version` документа OpenAPI и в логе при старте; веб-приложение показывает обе версии внизу меню и на странице входа. Держите `info.version` в `ApiDesign/ClinicService.yaml` в соответствии с версией.

## Миграции базы данных

Для каждого провайдера свой набор миграций (`Migrations/Sqlite`, `Migrations/Mssql`, `Migrations/Pgsql`). Одно и то же изменение добавляется во все три:

```bash
cd CSBackEnd/ClinicServiceDAL
for c in Sqlite Mssql Pgsql; do
  dotnet ef migrations add <Имя> \
    --startup-project ../WS_ClinicService --project . \
    --context ${c}ClinicDbContext --output-dir Migrations/$c
done
```

Применение к файлу SQLite:

```bash
CLINIC_CONNECTION_STRING="Data Source=/полный/путь/clinic.db" \
dotnet ef database update --startup-project ../WS_ClinicService --project . --context SqliteClinicDbContext
```

API также мигрирует базу само при старте, если `Database:AutoMigrate` равно true. Пока API запущено, на Windows его папка вывода заблокирована; добавьте `--configuration Release`, чтобы собирать в другое место.

## Как добавить ресурс (шаблон)

1. Сущность в `ClinicServiceContext/Entities` (для версионируемых данных наследуйте `SnapshotBase`).
2. DTO и интерфейс репозитория в `ClinicServiceBase`; репозиторий в `ClinicServiceDAL/Repositories`.
3. `DbSet` и настройка снимка в `ClinicDbContext`; миграции для всех провайдеров.
4. Запросы в `WS_ClinicService/Contracts/Requests`, запросы, команды и обработчики MediatR в `Core/Requests`.
5. Валидаторы FluentValidation в `Core/Validators`, карты AutoMapper в `Mapping`.
6. Тонкий контроллер; команда восстановления в `RestoreSnapshotRequests.cs`.
7. Описание в `ApiDesign/ClinicService.yaml` и `UML/Clinic.ncp`.

## Анимации в документации

GIF в `wiki/images` собраны из скриншотов браузера с запущенным приложением (по кадру на шаг, около 1,5 с каждый).

## Известные ограничения

- **Ссылки на врача используют `Id`.** Приёмы, диагнозы и записи хранят `Id` врача, а он меняется при каждом редактировании врача (создаётся новая версия). После правки врача старые приёмы перестают с ним совпадать. Запланированное исправление - везде ссылаться на врача по `EntityId` (claim `uid` в токене, форма приёма, фильтры).
- **Полисы доступны только администратору**, поэтому врач видит прочерк вместо номера полиса в списке медкарт.
- Токены хранятся в `localStorage`; refresh-токен в HttpOnly cookie был бы устойчивее к XSS.
- Эндпоинты «установка пароля по ссылке» (`/auth/password-setup/*`) и страница `/set-password` больше не используются при создании пользователя.
- Календарь врача показывает только будущие приёмы; прошедшие не выводятся.

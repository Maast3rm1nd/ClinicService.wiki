# Быстрый старт

[English](Getting-Started)

## Требования

- .NET SDK 10
- Node.js с npm (проект закреплён на npm 11)
- По желанию: SQL Server или PostgreSQL. SQLite работает «из коробки».

## 1. Запуск API

```bash
cd CSBackEnd/WS_ClinicService
dotnet run --launch-profile https
```

API слушает `http://localhost:5226`.

| Адрес | Что там |
|---|---|
| `/health` | Статус и версия API |
| `/scalar` | Интерактивный справочник API |
| `/openapi/v1.yaml` | Документ OpenAPI (только в Development) |

При старте API само применяет миграции (`Database:AutoMigrate`). Строка подключения по умолчанию указывает на файл SQLite `DataBase/clinic.db`.

### Настройка

Настройки лежат в `appsettings.json` и переопределяются переменными окружения (`Jwt__Secret`) или user secrets.

| Ключ | Назначение |
|---|---|
| `ConnectionStrings:Default` | База данных. Провайдер определяется по строке: `Data Source=...` - SQLite, `Host=...` - PostgreSQL, `Server=...` или `Initial Catalog=...` - SQL Server |
| `Jwt:Secret` | Ключ подписи, не короче 32 байт. **Обязателен** вне Debug-сборки. Debug-сборка в окружении Development использует встроенный ключ |
| `Jwt:Issuer`, `Jwt:Audience` | Издатель и аудитория токена |
| `Jwt:ExpiresMinutes` | Время жизни access-токена (по умолчанию 15) |
| `Auth:Bootstrap:Login` / `Password` / `FullName` | Создаёт первого администратора при старте. Задавайте логин и пароль вместе |
| `Database:AutoMigrate` | Применять миграции при старте |

Пример первого запуска в Release-сборке:

```bash
export Jwt__Secret="замените-на-случайную-строку-от-32-байт"
export Auth__Bootstrap__Login="admin"
export Auth__Bootstrap__Password="длинный-начальный-пароль"
dotnet run -c Release --project CSBackEnd/WS_ClinicService
```

## 2. Запуск веб-приложения

```bash
cd CSFrontEnd
npm install
npm start
```

Откройте `http://localhost:4200`. Сборка для разработки обращается к `http://localhost:5226` (см. `src/environments/environment.ts`); API разрешает CORS только с `localhost:4200`.

## 3. Вход

Войдите под администратором, которого создали через bootstrap. Врачей создавайте в разделе **New user**. Администратор задаёт начальный пароль, а пользователь при первом входе обязан заменить его (см. [руководство пользователя](User-Guide-RU)).

## Утилита БД

`CSBackEnd/ClinicServiceDBTools` - консольная утилита подготовки баз SQL Server и PostgreSQL. Версию печатает в баннере.

## Docker

`CSBackEnd/WS_ClinicService/Dockerfile` собирает образ API (порты 8080 и 8081).

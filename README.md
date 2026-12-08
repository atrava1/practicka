# Конференции.РФ

Итог методички 2026: база данных PostgreSQL + backend (ASP.NET Core) + сайт (React + Vite).

```
rf_project/
├── db/    rf_conferences.sql, rf_admin.sql
├── Api/   backend, http://localhost:5064 (Swagger: /swagger)
└── Web/   сайт,    http://localhost:5173
```

## 1. База данных (pgAdmin)
1. Создайте базу `rf_conferences`.
2. В Query Tool выполните `db/rf_conferences.sql`, затем `db/rf_admin.sql`.
3. Проверка: `SELECT login, role_id FROM users;` -> `Conf2027`, `role_id = 2`.

## 2. Backend
1. В `Api/appsettings.json` в `DefaultConnection` замените **Password** (а при необходимости Port и Username) на свои.
2. Запуск:
   ```bash
   cd Api
   dotnet run --launch-profile http
   ```
3. Проверка: `http://localhost:5064/swagger`, затем `POST /api/auth/login` с `Conf2027` / `Demo77`
   (должен прийти токен и `"role": "Admin"`), и `http://localhost:5064/api/rooms`.

## 3. Сайт
```bash
cd Web
npm install
npm run dev
```
Откройте `http://localhost:5173`. Проверка типов: `npx tsc -b`.

Администратор: `Conf2027` / `Demo77`. Обычного пользователя создайте через «Регистрация».

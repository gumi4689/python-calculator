# REST API для управления пользователями

Простой REST API для управления базой данных пользователей, построенный на Flask.

## Функции

- Создание, чтение, обновление и удаление пользователей (CRUD)
- Хеширование паролей для безопасности
- SQLite база данных
- JSON API endpoints

## Установка

1. Установите зависимости:
```bash
pip install -r requirements.txt
```

2. Запустите приложение:
```bash
python app.py
```

API будет доступен по адресу `http://localhost:5000`

## API Endpoints

### GET /api/health
Проверка состояния API

### GET /api/users
Получить всех пользователей

### GET /api/users/{id}
Получить пользователя по ID

### POST /api/users
Создать нового пользователя
```json
{
    "username": "имя_пользователя",
    "email": "email@example.com",
    "password": "пароль"
}
```

### PUT /api/users/{id}
Обновить пользователя
```json
{
    "username": "новое_имя",
    "email": "новый_email@example.com",
    "password": "новый_пароль"
}
```

### DELETE /api/users/{id}
Удалить пользователь

## Примеры использования

### Создание пользователя
```bash
curl -X POST http://localhost:5000/api/users \
  -H "Content-Type: application/json" \
  -d '{"username": "john", "email": "john@example.com", "password": "secret123"}'
```

### Получение всех пользователей
```bash
curl http://localhost:5000/api/users
```

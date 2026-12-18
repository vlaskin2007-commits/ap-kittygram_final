## Переменные окружения
Для работы проекта необходим файл `.env` со следующими переменными:
- `POSTGRES_USER` - имя пользователя БД
- `POSTGRES_PASSWORD` - пароль пользователя БД
- `POSTGRES_DB` - имя базы данных
- `POSTGRES_HOST` - хост БД (db)
- `POSTGRES_PORT` - порт БД (5432)
- `SECRET_KEY` - секретный ключ Django
- `ALLOWED_HOSTS` - разрешенные хосты (localhost,127.0.0.1,backend)

## Команды для локального запуска (через сборку)
```bash
docker compose down
docker compose up -d
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py collectstatic --noinput
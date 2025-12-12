# Новостной портал на Django

Веб-приложение для публикации новостей на Django.

## Установка

1. Клонируйте репозиторий:
```bash
git clone git@github.com:nikitazh12/news_project.git
cd news_project
```

2. Установите зависимости:
```bash
uv sync
```

3. Выполните миграции:
```bash
uv run python manage.py migrate
```

4. Создайте суперпользователя:
```bash
uv run python manage.py createsuperuser
```

## Запуск

```bash
uv run python manage.py runserver
```

Приложение будет доступно по адресу: http://127.0.0.1:8000/

Админ-панель: http://127.0.0.1:8000/admin/

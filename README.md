# Блогикум 3

Учебный Django-блог с публикациями, комментариями, профилями и загрузкой изображений.

## Запуск

Python 3.12:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py createsuperuser
python blogicum/manage.py runserver
```

В Windows активируйте окружение командой .venv\Scripts\activate.

## Проверка

```bash
python -m pytest
```

Для развёртывания задайте переменную DJANGO_SECRET_KEY и настройте параметры безопасности Django.

# Django 5 Blog (ЛР 7–9, ПЧМИ)

Учебный проект блога на **Django 5**, реализованный по книге *Django 5 By Example* (главы 1–3).

## Выполненный функционал
- **ЛР 7 (Глава 1):** модель `Post`, кастомный менеджер `PublishedManager`, админ-панель, список постов, детальная страница, пагинация по 3 поста, базовые шаблоны и CSS.
- **ЛР 8 (Глава 2):** канонические URL (`год/месяц/день/слаг`), отправка постов по электронной почте (консольный backend), модель `Comment`, форма добавления комментариев.
- **ЛР 9 (Глава 3):** теги (`django-taggit`), фильтрация по тегам, блок похожих постов, кастомные шаблонные теги и фильтр `markdown`, RSS-лента (`/blog/feed/`), карта сайта (`/sitemap.xml`), поиск по постам (`/blog/search/`).

## Требования
- Python 3.12+
- Django 5.x
- `django-taggit`
- `markdown`

## Установка и запуск
```bash
python -m venv venv
.\venv\Scripts\Activate.ps1   # Windows PowerShell
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
## После запуска:


- Блог: `http://127.0.0.1:8000/blog/`
- Админ-панель: `http://127.0.0.1:8000/admin/`
- RSS-лента: `http://127.0.0.1:8000/blog/feed/`
- Карта сайта: `http://127.0.0.1:8000/sitemap.xml`
- Поиск: `http://127.0.0.1:8000/blog/search/`

## Схема базы данных

- **`Post`**: `title`, `slug` (уникален на дату публикации), `author` (FK → `User`), `body`, `publish`, `created`, `updated`, `status` (`DF`/`PB`), `tags` (`TaggableManager`).
- **`Comment`**: `post` (FK → `Post`), `name`, `email`, `body`, `created`, `updated`, `active`.
```[cite: 18]

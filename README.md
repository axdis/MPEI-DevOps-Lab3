# Лабораторная работа 3 — Единый поиск по московским событиям

## Вариант 30

разработал интерфейс единого текстового поиска по четырём типам сущностей: события, артисты, площадки и мероприятия.

Юзер вводит запрос один раз. Фронт одновременно отправляет четыре GET-запроса к бэку и показывает найденные сущности в отдельных разделах с количеством результатов.

## Стек

- фронт: HTML, CSS, JavaScript;
- веб-сервер и прокси: NGINX;
- бэк: `ghcr.io/nelkor/moscow-events:1.0.0` (FastAPI);
- бд: PostgreSQL 17 + PostGIS 3.6;

Бэк не копируется в этот репозиторий: используется готовый контейнер из исходного проекта `nelkor/moscow-events`.

## Структура проекта

```text
.
├── compose.yml
├── .env.example
├── .gitignore
├── README.md
└── frontend
    ├── Dockerfile
    ├── nginx.conf
    ├── index.html
    ├── styles.css
    └── app.js
```

## Запуск

требуется докер декстоп

1. Склонируйте свой репозиторий:

   ```bash
   git clone https://github.com/<ваш-профиль>/<имя-репозитория>.git
   cd <имя-репозитория>
   ```

2. Создайте файл `.env` на основе примера:

   ```bash
   cp .env.example .env
   ```

3. При необходимости измените пароль PostgreSQL в `.env`. Не публикуйте `.env` в GitHub.

4. Соберите и запустите приложение:

   ```bash
   docker compose up -d
   ```

5. Откройте интерфейс:

   [http://localhost:8080](http://localhost:8080)

Первый билд может занять несколько минут, пока докер скачает образы, бд инициализируется, а бэк применит.

## Остановка

```bash
docker compose down
```

для остановки с удалением бд и всех данных:

```bash
docker compose down -v
```

Команда с `-v` безвозвратно удаляет содержимое тома бд.

## Проверка состояния

```bash
docker compose ps
docker compose logs -f backend
docker compose logs -f frontend
docker compose logs -f db
```

Проверка бэка через NGINX:

- API: `http://localhost:8080/api/v1/meta`
- Swagger UI: `http://localhost:8080/docs`
- OpenAPI JSON: `http://localhost:8080/openapi.json`
- Готовность бэк и БД: `http://localhost:8080/health/ready`

## Как устроен поиск

После отправки формы `frontend/app.js` выполняет параллельно следующие запросы:

| Тип результата | Endpoint |
|---|---|
| События | `GET /api/v1/events?q=<запрос>&page=1&page_size=12` |
| Артисты | `GET /api/v1/artists?q=<запрос>&page=1&page_size=12` |
| Площадки | `GET /api/v1/venues?q=<запрос>&page=1&page_size=12` |
| Серии | `GET /api/v1/series?q=<запрос>&page=1&page_size=12` |

Параметр `q` — текстовый поисковый запрос бэка. Для каждого каталога отображается собственный список результатов. Если один из запросов завершился ошибкой, остальные категории всё равно показываются.

Запросы выполняются относительно текущего адреса (`/api/v1/...`). Поэтому браузеру не требуется обращаться к бэку по отдельному адресу и не требуется отдельная настройка CORS.


## Источники

- Backend: https://github.com/nelkor/moscow-events
- Документация API: https://nelkor.github.io/moscow-events/

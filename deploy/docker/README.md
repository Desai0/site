# Сайт в Docker

Два маленьких контейнера:

- `web`: готовые страницы (Caddy);
- `tracks`: программа страницы «треки» (`backend_scraper/index.js`).

Курсоры работают через SpacetimeDB Maincloud (`site-cursors`), на сервере для них ничего нет.
Контейнеры не видят остальные проекты, памяти им разрешено не больше 64 и 128 МБ.

## Перенести на новый сервер

Нужны Docker и папка проекта. Домен должен вести на новый сервер.

**Пустой сервер, порты 80 и 443 свободны.** Сертификат сайт получит сам:

```bash
cd deploy/docker
cp standalone.env .env
docker compose up -d --build
```

**На сервере уже есть nginx.** Сайт слушает только `127.0.0.1:8796`:

```bash
cd deploy/docker
docker compose up -d --build
```

Затем скопировать `nginx-host.conf` в `/etc/nginx/conf.d/desaichk.conf`, получить сертификат (`certbot`) и перезагрузить nginx.
Папки `/etc/nginx/private-profiles` на новом сервере может не быть, это не ошибка.

## Заявки на треки

Это единственные данные на сервере. Забрать со старого и положить на новый:

```bash
docker compose exec -T tracks tar -C /app/data -cf - . > tracks.tar
docker compose exec -T tracks tar -C /app/data -xf - < tracks.tar
```

## Обновить, выключить

```bash
docker compose up -d --build
docker compose down
```

`docker compose down -v` удаляет и заявки.

## Настройки

Необязательный файл `.env` рядом с `compose.yml`: `SITE_PORT`, `SITE_ADDRESS`, `CORS_ORIGINS`,
`VITE_SPACETIMEDB_HOST`, `VITE_SPACETIMEDB_DB_NAME`, `SPACETIMEDB_ORIGINS`.

Частоту заявок ограничивает `nginx-host.conf`. На пустом сервере без nginx такого ограничения нет.

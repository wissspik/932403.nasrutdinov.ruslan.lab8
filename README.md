# Лабораторная работа №8

Итоговый мини-проект. Вариант 13 — «Доска объявлений (куплю/продам)».

## Данные

- Группа: 932403
- Студент: Насрутдинов Руслан Фаилевич
- Вариант: 13

## Возможности

- Полный CRUD объявлений: создание, просмотр, редактирование и удаление.
- Поиск по заголовку.
- Фильтрация по категории, статусу и диапазону цен.
- Карточки объявлений и заметный индикатор «Продано».
- Модальное окно добавления/редактирования.
- Клиентская и серверная валидация, включая запрет отрицательной цены.
- Адаптивная вёрстка, семантические элементы, labels и ARIA-атрибуты.
- Безопасный вывод пользовательского контента через `textContent`.
- API-тесты на CRUD, фильтры и граничные значения.

## Схема БД

```text
ads
├── id INTEGER PRIMARY KEY AUTOINCREMENT
├── title TEXT NOT NULL
├── description TEXT NOT NULL
├── price REAL NOT NULL CHECK(price >= 0)
├── category TEXT NOT NULL
└── status TEXT CHECK(status IN ('active', 'sold', 'archived'))
```

SQL-скрипт создания таблицы находится в `schema.sql`.

## API

| Метод | Маршрут | Назначение |
| --- | --- | --- |
| `GET` | `/api/ads` | Получить объявления |
| `GET` | `/api/ads/:id` | Получить одно объявление |
| `POST` | `/api/ads` | Создать объявление |
| `PUT` | `/api/ads/:id` | Обновить объявление |
| `DELETE` | `/api/ads/:id` | Удалить объявление |
| `GET` | `/api/categories` | Список категорий |

Параметры фильтрации `GET /api/ads`:

- `category` — категория;
- `status` — `active`, `sold` или `archived`;
- `minPrice`, `maxPrice` — диапазон цены;
- `q` — поиск по заголовку.

Пример тела `POST`/`PUT`:

```json
{
  "title": "Настольная лампа",
  "description": "Три режима яркости, отличное состояние.",
  "price": 1800,
  "category": "Дом",
  "status": "active"
}
```

## Запуск

Требуется Node.js 22.5 или новее (используется встроенный `node:sqlite`).

```bash
npm install
npm start
```

Откройте `http://localhost:3000`. База создаётся автоматически в `data/ads.db`.

## Публичная ссылка

**Открыть сайт:** [https://patrick-presently-demanding-constitutional.trycloudflare.com](https://patrick-presently-demanding-constitutional.trycloudflare.com)

Ссылка обновлена 11 декабря 2026 года. Проверены загрузка страницы в браузере и ответы API. Используется [Cloudflare Quick Tunnel](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) с протоколом QUIC.

Для доступа должны работать компьютер, сервер приложения и процесс `cloudflared`. Это временный туннель: после его остановки ссылка перестанет работать, а при новом запуске будет выдан другой адрес. После перезапуска обновите ссылку в этом README.

## Запуск Cloudflare Tunnel

Требуются Node.js, npm и [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/). Установите зависимости в папке проекта:

```bash
npm install
```

В первом терминале запустите приложение на порту `3008`.

PowerShell:

```powershell
$env:PORT = "3008"
npm start
```

Bash (Linux, macOS или Git Bash):

```bash
PORT=3008 npm start
```

Во втором терминале откройте туннель (одинаковая команда для PowerShell и Bash):

```bash
cloudflared tunnel --url http://127.0.0.1:3008 --protocol quic --edge-ip-version 4 --no-autoupdate
```

Дождитесь сообщения `Registered tunnel connection` и откройте HTTPS-адрес из вывода `cloudflared`. Само появление адреса ещё не означает, что туннель подключился. Оставьте оба процесса запущенными; для остановки нажмите `Ctrl+C` в каждом терминале. Лабораторные №7 и №8 используют разные порты (`3007` и `3008`), поэтому их можно запускать одновременно.

## Тесты

```bash
npm test
```

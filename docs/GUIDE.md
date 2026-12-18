# Як виконати практикуми №5–8 (варіант 5, Кінотека)

Рекомендація: один репозиторій, після кожної лаби — окремий git-коміт (`lab5`, `lab6`, `lab7`, `lab8`).
Підготовка: імпорт `sql/schema.sql` (utf8mb4!), `php -S localhost:8080`.

## ПРАКТИКУМ №5 — AJAX + JSON
Файли: `api_list.php`, `api_add.php`, `index.php`, `script.js`.
1. **JSON-ендпоінт списку** — `api_list.php`: підключає `db.php`, робить `SELECT` (з `?q=` — `LIKE` через підготовлений запит), `header('Content-Type: application/json')`, `echo json_encode(...)`. Перевірка: відкрити `http://localhost:8080/api_list.php` у браузері — має бути JSON.
2. **Сторінка з контейнером** — у `index.php` порожній `<section id="results">` і `<input id="search">`; жодного PHP-виводу таблиці всередині.
3. **Завантаження при відкритті** — в кінці `script.js` виклик `loadList()` → `fetch('api_list.php')` → `.json()` → `renderMovies()` будує картки через `createElement`.
4. **Живий пошук** — подія `input` на `#search` → `fetch('api_list.php?q=' + encodeURIComponent(...))` → перемальовування. (Є затримка 250 мс і захист від застарілих відповідей.)
5. **Ендпоінт додавання** — `api_add.php`: приймає JSON-тіло (`php://input`) або `$_POST`, валідує, `INSERT` підготовленим запитом, відповідає **201** і доданим записом.
6. **Додавання без перезавантаження** — `submit` форми: `event.preventDefault()`, `fetch(..., {method:'POST'})`, після успіху картка додається в DOM. Саме для варіанта 5: сервер повертає `genre_avg_rating`, і JS **перераховує/оновлює середній рейтинг жанру в усіх картках цього жанру** (підсвічується жовтим) та підсумок над списком.
7. **Помилки** — `requestJson()` перевіряє `response.ok`, ловить мережеву помилку (`catch`) і показує текст у `#message` на сторінці. Перевірка: зупиніть MySQL або відправте порожню форму через DevTools.
8. **DevTools** — вкладка Network (фільтр Fetch/XHR): мають бути запити `api_list.php`/`api_add.php`; вкладка Elements: DOM змінюється, а документ не перезавантажується (у Network немає нового запиту типу `document`). Зробіть скриншоти для звіту.

## ПРАКТИКУМ №6 — власний API
Файли: `api.php`, `API.md`.
1. **Контракт** — таблиця в `API.md` (метод, ресурс, параметри, приклади відповідей).
2. **Точка входу** — `api.php` одразу ставить `Content-Type: application/json`, читає `REQUEST_METHOD`, `resource`, `id`.
3. **Маршрутизація** — `if/elseif` за парою метод+ресурс; невідомий ресурс → 404 + JSON.
4. **GET** — список (200) і `id=N` (200 або 404; некоректний id → 400).
5. **POST створення** — обов'язкові поля (`title, director, year, genre, rating`) → 400 з назвами полів; `INSERT` підготовлений; відповідь **201**.
6. **Доменна дія** `action=rate` — додає оцінку в `ratings`, перераховує середнє, оновлює `movies.rating`, повертає новий середній `rating`.
7. **Некоректні запити** — 405 з заголовком `Allow` для непідтримуваних методів; 400 для поганих параметрів.
8. **Ручна перевірка** — `bash tests/api_smoke.sh` (або Postman): перевіряє всі коди 200/201/400/403/404/405. Для скриншотів: `curl -i ...` показує код статусу.
> Примітка: POST потребує CSRF-токен (це вимога практикуму №8, реалізована наскрізно). Токен отримують `GET api.php?resource=csrf` із cookie-сесією (див. `API.md`).

## ПРАКТИКУМ №7 — навантаження та оптимізація
Файли: `seed.php`, `profile.php`, `sql/lab7_index_explain.sql`, `lib/cache.php`, `lib/repository.php`.
0. Підготовка: `php seed.php 1000` (тестові дані, щоб різниця була помітною). Індекс на цьому етапі ще **не створюємо**.
1. **База «до»** — `php profile.php` (використовує `microtime(true)` і `memory_get_peak_usage(true)`); також `api.php?resource=movies&profile=1` пише рядок у `error_log`, а відповідь містить заголовки `X-Time-Ms`, `X-Peak-Memory-MB`, `X-Query-Count`. Запишіть рядок «Список + N+1».
2. **ab «до»** — `ab -n 200 -c 20 "http://localhost/api.php?resource=movies&mode=slow"` (`ab.exe` у `xampp\apache\bin`). Запишіть Requests per second, Time per request (mean), Failed requests.
3. **Лічильник запитів** — `CountingPDO` у `db.php` рахує `query()`/`exec()`/`execute()`; видно **1006 запитів** на 1005 фільмів = проблема N+1.
4. **Індекс** — виконайте `sql/lab7_index_explain.sql` (phpMyAdmin або mysql): EXPLAIN до (`type=ALL`, `rows≈1005`) → `CREATE INDEX idx_movies_genre ON movies (genre)` → EXPLAIN після (`type=ref`, `rows` ≈ кількість фільмів жанру).
5. **Усунення N+1** — `attachGenreAverages($pdo, $movies, false)` робить один `GROUP BY genre` (прапорець `slow=true` лишено, щоб відтворювати «до»). Повторіть `profile.php`: запитів стало 2.
6. **Кеш** — `topRated($limit)` через `cachedQuery()` (файловий кеш, TTL 60 с). Інвалідація: `cacheInvalidate()` викликається в `createMovie`, `rateMovie`, `deleteMovie`. Перевірка: `api.php?resource=movies&top=10` двічі — другий без SQL (`X-Query-Count: 0`); потім додайте фільм/оцінку — кеш скидається.
7. **Повторні вимірювання** — `profile.php` і ті самі `ab` на `api.php?resource=movies` (оптимізовано) та `...&top=10` (кеш).
8. **Звіт** — `docs/REPORT_LAB7.md`: таблиця до/після + одне речення причини.

## ПРАКТИКУМ №8 — безпека
Файли: `movies.php`, `movies.js`, `bootstrap.php`, `tests/security_check.sh`, `docs/REPORT_LAB8.md`.
1. **SQLi** — перегляньте всі запити (`grep -rn "query(\|prepare(" .`): жодної конкатенації `$_GET/$_POST`. Перевірка: `movies.php?genre=' OR '1'='1` → порожній список.
2. **XSS** — додайте фільм з назвою `<script>alert(1)</script>` (форма `movies.php` або `index.php`): вікно alert не з'являється, текст відображається як є. Вивід екранується `e()`; у JS — `textContent`.
3. **CSRF** — кожна форма (`add`, `rate`, `delete`) містить прихований `csrf_token`; сервер перевіряє `hash_equals`. Перевірка: `curl -X POST movies.php -d "action=rate&id=1&rating=5"` → **403**; зі старим токеном → **403**.
4. **Валідація** — надішліть запит напряму (curl) без полів/з `year=-1`: сервер відхиляє (`validateMovieInput`).
5. **Небезпечні дії** — видалення лише POST (`movies.php`, форма з токеном і `confirm()` у `movies.js`). Поясніть у звіті, що `confirm()` — не повний захист (його обходить curl), захист — токен.
6. **Помилки** — зупиніть MySQL і відкрийте сторінку: бачите «Внутрішня помилка», а деталі — в логу PHP (`error_log`).
7. **Звіт «до/після»** — `docs/REPORT_LAB8.md` (payload + фрагмент виправлення для SQLi, XSS, CSRF). Щоб показати реальне «до», тимчасово замініть код на вразливий варіант зі звіту, зробіть скриншот і поверніть назад.
8. **Захист курсу** — перевірте, що `index.php`, `movies.php`, `api.php` працюють разом. Тези для виступу 3–5 хв:
   * що реалізовано: AJAX-фронтенд, власний API (коди 200/201/400/403/404/405), доменна дія rate;
   * ключові рішення: окрема таблиця `ratings` для перерахунку середнього, єдиний формат JSON, один репозиторій із підготовленими запитами, файловий кеш із інвалідацією;
   * вимірювання: N+1 → GROUP BY, 1006 → 2 запити, 6.8 → 366 req/s (з кешем — понад 4500);
   * вразливості: SQLi, XSS, CSRF, GET-видалення, «сирі» помилки — що знайдено й як усунено.

## Що я перевіряв
`tests/api_smoke.sh` і `tests/security_check.sh` пройдено повністю (PHP 8.3 + MariaDB); профілювання й `ab` виконано. **Фронтенд у браузері (`script.js`) я не запускав** — перевірте його вручну за кроками 3–8 практикуму №5.

# Звіт до практикуму №8 (варіант 5, Кінотека): аудит безпеки «до / після»

Цілі варіанта 5: SQLi — фільтр `genre`; XSS — `title`/`director`; CSRF — форма оцінки `rating`; небезпечна дія — видалення фільму через GET без підтвердження.
Перевірки автоматизовано в `tests/security_check.sh` (і `tests/api_smoke.sh`). Фрагменти «ДО» — типовий вигляд коду перед аудитом (так він і виглядає, якщо написати «в лоб»); «ПІСЛЯ» — код у проєкті.

## 1. SQL-ін'єкція
Payload: `' OR '1'='1` у параметрі `genre` (`movies.php?genre=…`, `api.php?resource=movies&genre=…`).
* ДО (вразливо — повертає ВСІ рядки):
  ```php
  $rows = $pdo->query("SELECT * FROM movies WHERE genre = '" . $_GET['genre'] . "'")->fetchAll();
  ```
* ПІСЛЯ (`lib/repository.php`, `findMovies`/`findByGenre`):
  ```php
  $stmt = $pdo->prepare('SELECT ... FROM movies WHERE genre = :genre ORDER BY id');
  $stmt->execute([':genre' => $genre]);
  ```
* Результат перевірки: API повертає `{"success":true,"data":[]}`, на сторінці 0 рядків. Те саме для `q=%' OR '1'='1` в `api_list.php` (там додатково екрановано `%`/`_` у LIKE). Усі інші запити застосунку (INSERT/UPDATE/DELETE/агрегати) — також підготовлені; єдина конкатенація — `LIMIT` у `topRated()`, де значення вже приведене до `int` і обмежене 1–100.

## 2. XSS
Payload: `<script>alert(1)</script>` у `title`, `<img src=x onerror=alert(1)>` у `director`.
* ДО: `echo '<td>' . $row['title'] . '</td>';` (і `innerHTML = movie.title` у JS) — скрипт виконується при кожному перегляді списку (stored XSS).
* ПІСЛЯ: сервер — `e()` = `htmlspecialchars($v, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')` у всіх місцях виводу `movies.php`; клієнт (`script.js`) — `textContent`/`createElement` замість `innerHTML` з даними користувача; додатково заголовок `Content-Security-Policy: script-src 'self'` (не дозволяє inline-скриптів).
* Результат: у HTML лише `&lt;script&gt;alert(1)&lt;/script&gt;`, сирих `<script>` — 0 (див. вивід `security_check.sh`).

## 3. CSRF
Перевірка: POST без токена / зі старим токеном на `movies.php` (форма оцінки) та на `api.php`/`api_add.php`.
* ДО: форма `rate` приймала POST лише за наявності сесії — сторонній сайт міг автоматично надіслати таку форму.
* ПІСЛЯ: токен `bin2hex(random_bytes(32))` у `$_SESSION`, прихований `csrf_token` у кожній формі, перевірка `hash_equals` (`csrfValid()`); для API — заголовок `X-CSRF-Token`.
* Результат: без токена → **403**, зі старим (`deadbeef`) → **403**, з чинним → 302 (дію виконано).

## 4. Валідація на сервері
Запит напряму (curl), в обхід `required`: порожні `title/director/genre`, `year=-1`, `rating=abc` → відхиляється (сторінка: повідомлення про помилку; API: **400** з переліком полів). Нічого не записується в БД.

## 5. Небезпечні дії через GET
* ДО: `<a href="delete.php?id=5">Видалити</a>` — видалення за посиланням, без підтвердження.
* ПІСЛЯ: видалення лише `POST` + CSRF-токен + `confirm()` (`movies.js`; це лише зручність — реальний захист токен). `GET movies.php?action=delete&id=2` нічого не видаляє (перевірено: кількість фільмів до/після однакова).

## 6. Обробка помилок
`display_errors=0`, `log_errors=1`; глобальний `set_exception_handler` у `bootstrap.php` пише деталі в `error_log()`, користувач бачить «Внутрішня помилка сервера» (HTML або JSON, код 500). Перевірено вимкненою БД: відповідь без тексту `PDOException`, у лозі — повний опис.

# Mobile Traffic Testing (Proxyman)

Практика перехвата, инспекции и подмены HTTPS-трафика мобильного приложения на Android-эмуляторе.

## 📱 Перехват и мокирование трафика (Proxyman + Android Emulator)

Сценарий выполнен на базе тестового приложения **Proxyman Android Sample App** (библиотека OkHttp) и эмулятора **Medium Phone API 37.0** с проксированием трафика через **Proxyman** (`127.0.0.1:9090`).

### 1. Запуск приложения и отправка `GET`-запроса
Запуск тестового приложения на Android-эмуляторе и отправка `GET`-запроса на `https://httpbin.proxyman.app/get`.

![Эмулятор GET запрос](Proxyman/01_emulator_get_response.png)

### 2. Перехват и расшифровка HTTPS-трафика в Proxyman
Фиксация запроса (`200 OK`), проверка заголовков (`User-Agent: okhttp/4.12.0`) и тела JSON-ответа.

![Перехват GET в Proxyman](Proxyman/02_proxyman_get_capture.png)

### 3. Настройка правила Map Local для подмены `POST`-ответа
Создание правила **Map Local** (`Fake POST response`) для `POST /post` с кастомным JSON-ответом (`200 OK`).

![Настройка Map Local](Proxyman/03_proxyman_map_local_rule.png)

### 4. Исходный `POST`-запрос до применения подмены
Проверка реального ответа сервера (`200 OK`, 541 B) на `POST`-запрос с телом `{"message": "Hello from Android!"}`.

![POST до подмены](Proxyman/04_proxyman_post_original.png)

### 5. Срабатывание правила Map Local (`POST` после подмены)
Запрос помечен как изменённый (`Edited`), ответ отдан локально (`11ms`) с подменённым JSON.

![POST после подмены](Proxyman/05_proxyman_post_mocked.png)

### 6. Проверка отображения мок-ответа в UI эмулятора
Клиентское приложение на Android корректно принимает и отображает подменённый JSON-ответ без ошибок.

![Эмулятор после подмены](Proxyman/06_emulator_post_mocked_ui.png)

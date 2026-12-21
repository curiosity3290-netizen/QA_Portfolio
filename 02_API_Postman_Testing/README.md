# API Testing — OpenWeatherMap (Postman)

Коллекция для ручного и автоматизированного тестирования REST API погодного сервиса **OpenWeatherMap** (`Current Weather Data`).

## 📁 Состав раздела
- **`OpenWeatherMap_API_Tests.postman_collection.json`** — экспортированная коллекция Postman с 3 запросами и автотестами на JavaScript (`pm.test`).

## 🧪 Покрытие тестами

1. **`Get Current Weather by ZIP (Positive)`** — `GET /data/2.5/weather`
   - Проверка статус-кода `200 OK`.
   - Валидация структуры JSON-ответа (наличие `coord`, `weather`, `main`, `name`).
   - Проверка типов данных и корректности значений (числовые поля температуры, давление, влажность > 0).
   - Всего проверок: 10.

2. **`Get Weather - Invalid API Key (401)`**
   - Негативный сценарий: невалидный `appid=invalid_key_123`.
   - Проверка статус-кода `401 Unauthorized`.
   - Проверка тела ответа: `cod = 401`.

3. **`Get Weather - Invalid ZIP (404)`**
   - Негативный сценарий: несуществующий индекс `zip=00000`.
   - Проверка статус-кода `404 Not Found`.
   - Проверка тела ответа: `cod = "404"`, сообщение содержит `city not found`.

## 🚀 Как запустить локально
1. Скачайте файл `OpenWeatherMap_API_Tests.postman_collection.json`.
2. Откройте **Postman** → **Import** → выберите скачанный файл.
3. Откройте запрос → вкладка **Params**.
4. В параметре `appid` замените `YOUR_API_KEY` на свой бесплатный API-ключ с [openweathermap.org](https://openweathermap.org/api).
5. Нажмите **Send** и проверьте результаты во вкладке **Test Results**.j
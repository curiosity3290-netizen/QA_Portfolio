# API Testing — OpenWeatherMap (Postman)

Коллекция для автоматизированного и ручного тестирования REST API погодного сервиса **OpenWeatherMap** (`Current Weather Data`).

## 📄 Состав раздела

* **`OpenWeatherMap_API_Tests.postman_collection.json`** — экспортированная коллекция Postman с запросом и автотестами на JavaScript (`pm.test`).

## 🧪 Покрытие тестами

В запросе **`Get Current Weather by ZIP (Positive)`** (`GET /data/2.5/weather`) реализованы следующие проверки во вкладке *Scripts (After response)*:

* Проверка HTTP статус-кода ответа (`200 OK`).
* Валидация структуры JSON-ответа (наличие ключевых объектов `coord`, `weather`, `main`, `name`).
* Проверка типов данных и корректности значений (соответствие названия города/индекса `95050`, числовой тип температуры в шкале `imperial`).

## 🚀 Как запустить локально

1. Скачайте файл `OpenWeatherMap_API_Tests.postman_collection.json`.
2. Откройте **Postman** и нажмите **Import** (в левом верхнем углу), выберите скачанный файл.
3. Откройте запрос `Get Current Weather by ZIP (Positive)` → вкладка **Params**.
4. В поле `appid` замените значение `YOUR_API_KEY` на свой бесплатный API-ключ, полученный на сайте [openweathermap.org](https://openweathermap.org/api).
5. Нажмите **Send** и проверьте результаты выполнения тестов во вкладке **Test Results**.
# QA Portfolio — Ручное тестирование (Web / API / Mobile)

Практические артефакты по ручному тестированию: тест-кейсы, баг-репорты, API-коллекция с автотестами и перехват мобильного HTTPS-трафика. Теория Manual QA сдана на 100/100.

## 📁 Проекты

| Раздел | Что демонстрирует | Инструменты |
|---|---|---|
| **[01_Web_Testing_Checkout](./01_Web_Testing_Checkout/README.md)** | Авторизация, форма заявки, вёрстка страниц: тест-кейсы из Qase, баг-репорты из Jira и DevTools | Jira, Qase, DevTools |
| **[02_API_Postman_Testing](./02_API_Postman_Testing/README.md)** | REST API OpenWeatherMap: проверки `200 OK`, `401 Unauthorized`, `404 Not Found` + JS-автотесты | Postman, JavaScript |
| **[03_Mobile_Proxyman](./03_Mobile_Proxyman/README.md)** | Перехват HTTPS на Android-эмуляторе и подмена ответа `POST` через `Map Local` | Proxyman, Android Studio |

### Детали по разделам
- **Web:** [Test_Cases](./01_Web_Testing_Checkout/Test_Cases/) (Qase.io) и [Bug_Reports](./01_Web_Testing_Checkout/Bug_Reports/) (включая `bug_report_template.md`).
- **API:** коллекция [OpenWeatherMap_API_Tests.postman_collection.json](./02_API_Postman_Testing/OpenWeatherMap_API_Tests.postman_collection.json).
- **Mobile:** 6 скриншотов-доказательств перехвата и мокирования в папке `Proxyman/`.

## 🛠 Стек
- **Тест-менеджмент и дефекты:** Jira, Qase.io, Markdown
- **API и трафик:** Postman (`pm.test`), Chrome DevTools, Proxyman
- **Среда и версии:** Git, GitHub, VS Code
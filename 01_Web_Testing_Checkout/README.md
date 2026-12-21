# Web Testing (UI, Functional & Bug Reports)

Практика ручного функционального и UI-тестирования веб-интерфейсов: проверка форм авторизации, заявок и отображения страниц с фиксацией тест-кейсов и отчётов о дефектах.

## 📁 Содержимое раздела

* **[Test_Cases/](./Test_Cases/)** — позитивные и негативные тест-кейсы (перенесены из Qase.io):
  * [login_page.md](./Test_Cases/login_page.md) — проверки страницы авторизации.
  * [lead_form.md](./Test_Cases/lead_form.md) — 4 тест-кейса на валидацию и отправку формы заявки + 1 кейс на фильтрацию каталога.
* **[Bug_Reports/](./Bug_Reports/)** — оформленные отчёты о дефектах с шагами воспроизведения, ожидаемым/фактическим результатом и анализом через Chrome DevTools:
  * [bug_001_login_error.md](./Bug_Reports/bug_001_login_error.md) — ошибка 500 при вводе спецсимволов в Email.
  * [fqa_001_main_page_layout.md](./Bug_Reports/fqa_001_main_page_layout.md) – [fqa_004_targetologist_empty_page.md](./Bug_Reports/fqa_004_targetologist_empty_page.md) — дефекты вёрстки, валидации форм, пустых страниц и ошибки в консоли DevTools.
  * [bug_report_template.md](./Bug_Reports/bug_report_template.md) — шаблон оформления баг-репорта.

> **Примечание по нумерации тест-кейсов:** идентификаторы `FT-1`, `FT-2`, `FT-4`, `FT-5`, `FT-9` сохранены из Qase.io (в репозиторий вынесена выборка кейсов). Пропуски в нумерации не являются ошибкой. Дефекты `FQA-001…FQA-004` перенесены из Jira (проект Final QA), `BUG-001` — локальный дефект по результатам проверки в DevTools.

## 🛠 Используемые инструменты

* **Тест-менеджмент:** Qase.io
* **Отслеживание дефектов:** Jira / Markdown
* **Инспекция и логи:** Chrome DevTools (Console, Elements, Network)
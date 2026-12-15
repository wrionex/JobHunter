# Development history / История разработки

## English

JobHunter reached a working local prototype stage. On October 20, 2026, real vacancy collection was confirmed during hands-on use: one search returned 268 listings before filtering, with five fresh results remaining. Work in Russia and SuperJob were both confirmed to return listings during earlier iterations. Filtering still needed refinement.

| Version | Milestone |
| --- | --- |
| Early MVP · October 2026 | Local Windows launcher, browser dashboard, source adapters, ranking, favourites, draft applications, CSV and scheduled search. |
| 0.2–0.9 | Intermediate archives survive. Changes for each individual build have not been independently reconstructed here. |
| 1.0 · October 26 | Modular adapters and scoring, improved rules, persistent application history, CSV, backups and database migration. |
| 1.1 · October 28 | Manual import with preview and duplicate protection, exclusion diagnostics, Zarplata.ru OAuth adapter. |

### Source integrations

| Source | Historical status |
| --- | --- |
| Work in Russia | Real listings confirmed in earlier hands-on use; official API adapter retained. |
| SuperJob | Real listings confirmed after an integration fix; later builds require a valid API key. |
| hh.ru | Early integration attempted; removed after access/indexing difficulties. |
| Zarplata.ru | OAuth adapter implemented; authenticated live access not confirmed in final audit. |
| Avito | No automatic collection; manual text/link import instead. |

### Technical scope

Python/FastAPI, SQLite, HTML/CSS/JavaScript. Official API adapters or manual import feed normalization, scoring and the local database. A browser dashboard provides filters, notes, drafts and export. The scheduler requires the app to be running. No automatic application submission.

The recovered 1.0 test report records 86 passing Python/API tests; 1.1 records 124 passing Python/API tests and a successful DOM/API integration scenario. These are historical reports, not a new test run. The final audit did not establish fresh live API access or full Windows acceptance for 1.1. This does not negate the earlier successful hands-on use.

Development is closed for now, by choice, after reaching a functional prototype. No restart date is announced.

## Русский

JobHunter дошел до рабочего локального прототипа. 20 октября 2026 года при практической проверке приложение получало реальные вакансии: один из поисков нашел 268 объявлений, после фильтрации осталось пять свежих. В ранних итерациях подтвердили получение вакансий из «Работы России» и SuperJob. Качество фильтрации еще требовало доработки.

| Версия | Этап |
| --- | --- |
| Ранний MVP · октябрь 2026 | Запуск на Windows, веб-панель, адаптеры источников, оценка вакансий, избранное, черновики, CSV, поиск по расписанию. |
| 0.2–0.9 | Промежуточные архивы сохранены. Изменения каждой сборки отдельно не восстановлены. |
| 1.0 · 26 октября | Модульные адаптеры и оценка, уточнение правил, сохранение истории, CSV, копии и миграция базы. |
| 1.1 · 28 октября | Ручной импорт с предпросмотром и защитой от дублей, диагностика отсева, OAuth-адаптер Зарплаты.ру. |

### Источники вакансий

| Площадка | Исторический статус |
| --- | --- |
| Работа России | Получение реальных вакансий подтверждено ранее; адаптер официального API сохранен. |
| SuperJob | Получение реальных вакансий подтверждено после исправления интеграции; поздним сборкам нужен действующий ключ API. |
| hh.ru | Ранний адаптер исключен после проблем с доступом и индексацией. |
| Зарплата.ру | OAuth-адаптер реализован; живой авторизованный доступ в финальном аудите не подтвержден. |
| Авито | Автоматического сбора нет; предусмотрен ручной импорт текста и ссылки. |

### Техническая часть

Python/FastAPI, SQLite, HTML/CSS/JavaScript. Адаптеры API и ручной импорт передают данные на обработку и оценку, затем в локальную базу. Веб-панель позволяет фильтровать вакансии, сохранять заметки и черновики, экспортировать данные. Планировщик работает при запущенном приложении. Автоматической отправки откликов нет.

В исторических отчетах зафиксированы 86 пройденных Python/API-тестов в 1.0 и 124 в 1.1, а также успешный сценарий DOM/API-интеграции в 1.1. Тесты сейчас повторно не запускались. Финальный аудит не подтверждал повторную проверку живых API и полноценную приемку 1.1 на Windows. Это не отменяет успешных запусков ранних версий.

Проект закрыт на неопределенный срок по решению автора. Даты возобновления разработки нет.

Исходные архивы в публичный репозиторий не загружены.

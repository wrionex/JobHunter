# Development history / История разработки

## English

On October 20, 2026, I ran JobHunter with real vacancies. One search returned 268 listings; five fresh results remained after filtering. Work in Russia and SuperJob returned listings in the early builds, though the filters still needed work.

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

The original reports record 86 passing Python/API tests in 1.0 and 124 in 1.1, along with a successful DOM/API integration test in 1.1. Live API access and full Windows acceptance were not verified again for 1.1. No tests were rerun for this archive.

I've put development on hold. I haven't set a date to return to the project.

## Русский

20 октября 2026 года я проверял JobHunter на реальных вакансиях. За один поиск нашлось 268 объявлений, после фильтрации осталось пять свежих. В ранних версиях работал сбор с «Работы России» и SuperJob, хотя сами фильтры еще требовали доработки.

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

По отчетам в версии 1.0 прошли 86 Python/API-тестов, в 1.1 прошли 124 и сценарий DOM/API-интеграции. Повторный запуск тестов для архива не проводился. Доступ к реальным API и полная приемка на Windows в версии 1.1 остались неподтвержденными.

Пока решил свернуть разработку. Дату возвращения к проекту не назначал.

Исходные архивы в публичный репозиторий не загружены.

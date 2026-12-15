<img src="./assets/job-hunter-archive.svg" alt="JobHunter — discontinued project, v1.1, October 2026" width="100%">

# JobHunter

> **DISCONTINUED / ПРОЕКТ ЗАКРЫТ**
>
> Development is on hold indefinitely. This repository documents a working prototype and its history, not an available service.
>
> Разработка заморожена на неопределенный срок. Здесь сохранена история рабочего прототипа, а не действующий сервис поиска работы.

[English](#english) · [Русский](#русский) · [Technical history / Техническая история](docs/development-history.md)

## English

JobHunter was a personal project for Windows. I wanted to spend less time browsing separate job boards and more time looking at vacancies that actually matched my schedule, experience and salary expectations.

It grew from a small vacancy collector into a local workspace with a browser interface, its own database and a rule-based recommendation system.

### What was built

| Feature | How it worked |
| --- | --- |
| Vacancy collection | Official API adapters, scheduled searches while the app was running, and manual refresh. |
| Matching | Scores from 0 to 100 based on configurable salary, experience, schedule and other criteria; explanations and exclusion reasons. |
| Search & filters | Categories, dates, text search, sources, saved and hidden vacancies. |
| Application workspace | Favourites, notes, editable draft messages, personal ratings and manually recorded applications. |
| Manual import | Paste vacancy text and an optional link, preview extracted information, review the score and save the card. |
| Local storage | SQLite database, CSV export, backups and migration between versions. |

### How it worked

**Collect or import → normalize → score → review → save / prepare a draft.**

A Python/FastAPI server ran locally on Windows and served an HTML dashboard in the browser. The app did not automatically submit applications or read private conversations.

### Why I stopped

The core local workflow was implemented, but reliable access to major job platforms remained the bottleneck. API adapters for Work in Russia, SuperJob and Zarplata.ru existed in the final recovered version, with different access requirements. Live access to the latter two was not established in the final audit; automatic collection from Avito was not implemented. The early hh.ru integration was removed from later versions.

During hands-on testing on October 20, real vacancies were returned by Work in Russia and SuperJob. One search found 268 listings before filtering, with five fresh results remaining. I decided to put the project on hold until better conditions for integrations become available. There is no planned restart date.

**Last recovered build:** 1.1, October 28, 2026. Its archived test report records 124 passing Python/API tests and a passing DOM/API integration scenario. These results do not establish live API availability or a verified final Windows release.

## Русский

JobHunter — личный проект для Windows. Хотелось перестать проверять десятки сайтов вручную и видеть вакансии, которые действительно подходят по графику, опыту и зарплате.

Из небольшого парсера проект вырос в локальное приложение с собственной базой, веб-интерфейсом и системой оценки вакансий по заданным критериям.

### Что успели реализовать

| Возможность | Как это работало |
| --- | --- |
| Сбор вакансий | Адаптеры официальных API, ручное обновление и поиск по расписанию, пока приложение запущено. |
| Оценка | От 0 до 100 баллов по настраиваемым критериям зарплаты, опыта, графика и другим условиям. Причины оценки и отсева были видны пользователю. |
| Поиск и фильтры | Категории, даты, поиск по тексту, источники, сохраненные и скрытые вакансии. |
| Работа с откликами | Избранное, заметки, редактируемые черновики, личные оценки и ручная отметка отправленных откликов. |
| Ручной импорт | Вставка текста объявления и необязательной ссылки, предпросмотр распознанных данных и оценки, сохранение карточки. |
| Хранение данных | Локальная SQLite-база, экспорт в CSV, резервные копии и перенос истории между версиями. |

### Как работало приложение

**Сбор или импорт → обработка данных → оценка → просмотр → сохранение или подготовка черновика.**

На Windows запускался локальный сервер Python/FastAPI, а интерфейс открывался в браузере. Автоматической отправки откликов и чтения личных переписок не было.

### Почему проект закрыт

Основные локальные функции были реализованы, однако стабильный доступ к крупным площадкам остался проблемой. В последней найденной версии были адаптеры «Работы России», SuperJob и Зарплаты.ру с разными требованиями к авторизации. Живой доступ к SuperJob и Зарплате.ру в финальном аудите не подтвержден; автоматический сбор с Авито не реализован. Ранний адаптер hh.ru был исключен из последующих версий.

20 октября при практической проверке приложение получало реальные вакансии из «Работы России» и SuperJob. Один поиск нашел 268 объявлений, после фильтрации осталось пять свежих. Я решил свернуть разработку до лучших времен: для дальнейшего развития нужен надежный доступ к источникам. Даты возвращения к проекту нет.

**Последняя найденная сборка:** 1.1 от 28 октября 2026 года. В сохраненном отчете зафиксированы 124 пройденных Python/API-теста и успешный сценарий DOM/API-интеграции. Это не подтверждает доступность реальных API или полноценную приемку последней версии на Windows.

---

`Python` · `FastAPI` · `SQLite` · `HTML / CSS / JavaScript` · `Windows`

[История разработки и ограничения / Development history](docs/development-history.md)

[wrionex](https://github.com/wrionex)

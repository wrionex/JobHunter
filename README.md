<img src="./assets/job-hunter-archive.svg" alt="JobHunter — discontinued project, v1.1, October 2026" width="100%">

# JobHunter

> **DISCONTINUED / ПРОЕКТ ЗАКРЫТ**
>
> I have put development on hold indefinitely. The app is no longer maintained.
>
> Разработка заморожена на неопределенный срок. Приложение больше не поддерживается.

[English](#english) · [Русский](#русский) · [Technical history / Техническая история](docs/development-history.md)

## English

I made JobHunter for my own job search on Windows. The idea was to collect vacancies from several sites and filter them by my schedule, experience and salary expectations. The first version was a simple parser. I later added a browser interface, a local database and configurable scoring rules.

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

The app collected or imported listings, normalized the data and scored each vacancy. Users could then review it, save it or prepare a draft.

A Python/FastAPI server ran locally on Windows and served an HTML dashboard in the browser. The app did not automatically submit applications or read private conversations.

### Why I stopped

On October 20, I tested the app with real listings from Work in Russia and SuperJob. One search found 268 listings; five fresh vacancies remained after filtering. Access to other job sites was harder to arrange. Version 1.1 had API adapters for Work in Russia, SuperJob and Zarplata.ru, each with its own access requirements. The final audit did not confirm live access to SuperJob or Zarplata.ru. I never added automatic collection from Avito, and removed the early hh.ru integration.

I decided to stop development for now because I couldn't get reliable access to the sources I needed. I haven't set a date to return to the project.

Last saved build: 1.1 (October 28, 2026). The test report records 124 passing Python/API tests and a successful DOM/API integration test. Live API access and final Windows acceptance remained unverified for this version.

## Русский

Я делал JobHunter для собственного поиска работы на Windows. Хотел собирать вакансии с нескольких сайтов и отбирать подходящие по графику, опыту и зарплате. Начал с простого парсера, потом добавил веб-интерфейс, локальную базу и настраиваемую оценку вакансий.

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

Приложение собирало или импортировало вакансии, обрабатывало данные и рассчитывало оценку. Затем можно было просмотреть объявление, сохранить его или подготовить черновик отклика.

На Windows запускался локальный сервер Python/FastAPI, а интерфейс открывался в браузере. Автоматической отправки откликов и чтения личных переписок не было.

### Почему проект закрыт

20 октября я проверял приложение на реальных вакансиях из «Работы России» и SuperJob. За один поиск нашлось 268 объявлений, после фильтрации осталось пять свежих. С подключением других площадок возникли сложности. В версии 1.1 были адаптеры «Работы России», SuperJob и Зарплаты.ру с разными требованиями к авторизации. В финальном аудите не удалось подтвердить живой доступ к SuperJob и Зарплате.ру. Автоматический сбор с Авито не добавил, а раннюю интеграцию hh.ru убрал.

Без надежного доступа к нужным площадкам продолжать разработку было сложно. Решил свернуть проект до лучших времен. Когда вернусь к нему, пока не знаю.

Последняя сохраненная сборка: 1.1 от 28 октября 2026 года. По отчету прошли 124 Python/API-теста и сценарий DOM/API-интеграции. Доступ к реальным API и полную приемку этой версии на Windows отдельно не подтвердили.

---

`Python` · `FastAPI` · `SQLite` · `HTML / CSS / JavaScript` · `Windows`

[История разработки и ограничения / Development history](docs/development-history.md)

[wrionex](https://github.com/wrionex)

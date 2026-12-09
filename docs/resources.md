# Реестр ресурсов сайта

Актуализация: 2026-12-09. Ссылки на действующие ресурсы и назначение. Доступ к настройкам зависит от прав владельца; ссылки не предоставляют авторизацию. Значения секретов не хранить в документации. Состояние проверять по [AGENTS.md](../AGENTS.md).

## 1. Сайт и опубликованные снимки

| Ресурс | Ссылка | Назначение |
|---|---|---|
| Production | https://nadenkamih.ru/ | Основной сайт без редактора |
| Dev | https://dev.nadenkamih.ru/ | Тестовый сайт с редактором |
| Production deployment.json | https://nadenkamih.ru/deployment.json | Версия, исходный SHA, ветка, домен |
| Dev deployment.json | https://dev.nadenkamih.ru/deployment.json | Те же метаданные Dev |
| Исходный репозиторий | https://github.com/mikhail-mikhaylov/tochka-spokoystvia | Единственный источник кода и правил |
| main | https://github.com/mikhail-mikhaylov/tochka-spokoystvia/tree/main | Стабильные исходники |
| dev | https://github.com/mikhail-mikhaylov/tochka-spokoystvia/tree/dev | Рабочие исходники |
| gh-pages | https://github.com/mikhail-mikhaylov/tochka-spokoystvia/tree/gh-pages | Технический снимок Production |
| Dev-репозиторий | https://github.com/mikhail-mikhaylov/tochka-spokoystvia-dev | Технический снимок Dev в main |

Оба репозитория и оба сайта публичны. Noindex не ограничивает доступ. Технические ветки не редактировать вместо src. Метаданные опубликованных веток можно прочитать через GitHub даже при недоступности прямого HTTP; это не подтверждает доступность домена.

## 2. Настройки и CI/CD

| Ресурс | Ссылка | Назначение |
|---|---|---|
| Workflow | https://github.com/mikhail-mikhaylov/tochka-spokoystvia/blob/main/.github/workflows/publish-pages.yml | Действующий алгоритм публикации |
| Publish GitHub Pages | https://github.com/mikhail-mikhaylov/tochka-spokoystvia/actions/workflows/publish-pages.yml | Запуски синхронизации, ручной Run workflow |
| Production Actions | https://github.com/mikhail-mikhaylov/tochka-spokoystvia/actions | Журнал синхронизации и Pages |
| Dev Actions | https://github.com/mikhail-mikhaylov/tochka-spokoystvia-dev/actions | Журнал Pages Dev |
| Production Pages | https://github.com/mikhail-mikhaylov/tochka-spokoystvia/settings/pages | gh-pages, custom domain, HTTPS |
| Dev Pages | https://github.com/mikhail-mikhaylov/tochka-spokoystvia-dev/settings/pages | main, custom domain, HTTPS |
| Проверка домена | https://github.com/settings/pages | Подтверждение владения доменом |
| Actions secrets | https://github.com/mikhail-mikhaylov/tochka-spokoystvia/settings/secrets/actions | Настройка PAGES_DEPLOY_TOKEN владельцем |
| Fine-grained tokens | https://github.com/settings/personal-access-tokens | Управление сроком и доступом токена владельцем |
| Регистратор | https://www.nic.ru/ | Домен nadenkamih.ru |
| DNS Timeweb | https://hosting.timeweb.ru/domains/settings/dns-editor?fqdn=nadenkamih.ru | DNS-записи домена |
| Vercel (история) | https://vercel.com/mikhailovbiz-9243/tochka-spokoystvia | Остановленный проект; не штатный хостинг |

PAGES_DEPLOY_TOKEN — имя секрета, не значение. Токен fine-grained с Contents Read and write только для двух репозиториев. При истечении срока владелец обновляет secret. Не запрашивать значение в чате. DNS, HTTPS, настройки Pages, доступ и хостинг не менять без отдельного поручения. Прямые URL панелей приведены как навигация; доступность авторизованных страниц не проверялась при составлении реестра.

## 3. Документация (все действующие инструкции в основном репозитории)

| Файл | Назначение |
|---|---|
| [README.md](../README.md) | Единая точка входа |
| [AGENTS.md](../AGENTS.md) | Обязательный регламент агента |
| [new-chat.md](new-chat.md) | Стартовый промпт и инструкция передачи задач |
| [project-state.md](project-state.md) | Датированная контрольная точка и следующие шаги |
| [architecture.md](architecture.md) | Структура кода |
| [design-system.md](design-system.md) | Визуальный паспорт v2.2 |
| [author-style.md](author-style.md) | Копия авторского стиля |
| [content-guide.md](content-guide.md) | Копия редакционной политики |
| [github-integration.md](github-integration.md) | CI/CD, авторизация, история миграции |
| [versioning.md](versioning.md) | Версии, коммиты и откат |
| [testing.md](testing.md) | Приёмка и журнал фактических проверок |
| [known-issues.md](known-issues.md) | Известные ограничения |
| [roadmap.md](roadmap.md) | План развития |
| [VERSION](../VERSION) | Текущая версия исходников данной ветки |
| [CHANGELOG.md](../CHANGELOG.md) | История версий |
| [assets/README.md](../assets/README.md) | Правила работы с ресурсами |

При изменении URL или схемы работы обновлять этот реестр и связанные документы в одном пакете. Не создавать альтернативный регламент.

## 4. Исходники и ресурсы

| Файл / каталог | Назначение |
|---|---|
| [src/index.html](../src/index.html) | Четыре сцены, восемь практик, SVG-маршруты, контакты, разметка редактора |
| [src/css/site.css](../src/css/site.css) | Стили и адаптивность |
| [src/js/site.js](../src/js/site.js) | Основные взаимодействия |
| [src/content/carousel.js](../src/content/carousel.js) | Слова тем; названия и обложки видео с 1.1.0 в index.html |
| [src/css/editor.css](../src/css/editor.css) | Стили редактора |
| [src/js/editor.js](../src/js/editor.js) | Замечания, localStorage, экспорт |
| [src/assets/](../src/assets/) | Логотип и растровые изображения |
| [archive/v0.14/](../archive/v0.14/) | Исторический архив, не исходник |

Для работы с незавершёнными изменениями читать соответствующие пути в dev на зафиксированном SHA. Оригинальный логотип и утверждённые изображения не заменять без поручения. Архив ZIP не распаковывать для обычных правок.

## 5. Контакты, уже используемые на сайте

Сверено с src/index.html на 2026-12-09; не считать проверкой доступности внешних платформ. Основное действие — Telegram.

| Канал | URL |
|---|---|
| Telegram | https://t.me/nadezhdamikhaylovaself |
| Threads | https://www.threads.com/@nadenkamih?hl=ru |
| Instagram | https://www.instagram.com/nadenkamih/ |
| VK | https://vk.ru/nadenkamih |

## 6. Внешние источники и инструменты

Taste Skill (Local) — подключаемый навык ChatGPT, не часть исходников сайта. Использовать при наличии, фиксировать реальные проверки и ограничения. Chromium/Playwright — при наличии sandbox-capable окружения, без отключения песочницы. GitHub connector — для чтения/записи репозитория при предоставленных правах. Не добавлять платные сервисы, внешние зависимости и трекеры без согласования.

Актуальные общие файлы проекта «Психология. Продвижение»: 01_Авторский_стиль_Надежды.md, 02_Редакционная_политика_и_таблица.md, 03_Эталонный_текст_Расставание.md (эталон GPT, не авторский оригинал), профиль и целевая аудитория. Они не являются публичными URL. Использовать доступные источники проекта при работе с текстами; репозиторные копии стиля/политики — справочные. Не публиковать внутренние материалы, клиентские данные, личные заметки или секреты. При недоступности источника запросить только нужное уточнение.

Справка GitHub Pages: https://docs.github.com/en/pages — проверять действующие ограничения и условия перед изменением формата сайта.

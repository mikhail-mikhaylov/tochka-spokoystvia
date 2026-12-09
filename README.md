# Точка спокойствия

Статический сайт без сборки и внешних зависимостей. Текущая версия исходников: 1.1.0. Фактическая версия каждой среды — в её deployment.json. Исходники — src/. Локально открыть src/index.html с соседними папками или выполнить `python -m http.server 8000 --directory src` и открыть http://localhost:8000.

## Быстрый старт агента
**Продолжаете работу из нового чата?** Откройте [инструкцию запуска](docs/new-chat.md) с готовым первым сообщением. Агент читает [AGENTS.md](AGENTS.md) (v2.4), [реестр ресурсов](docs/resources.md) и [контрольную точку проекта](docs/project-state.md), получает актуальные SHA dev/main, VERSION и diff. Далее читает только относящиеся к задаче файлы. Не использовать архивы как исходник.

| Среда | Источник → публикация | Адрес |
|---|---|---|
| Dev | dev → tochka-spokoystvia-dev/main | https://dev.nadenkamih.ru/ |
| Production | main → gh-pages | https://nadenkamih.ru/ |

GitHub Pages — единственный штатный хостинг, DNS Timeweb, HTTPS. Dev с редактором; Production без редактора; обе среды публичны по ссылке и пока noindex. Vercel остановлен, Git-связь сохранена, новые публикации BLOCKED.

## Публикация
Push изменений src/**, VERSION или .github/workflows/publish-pages.yml в dev/main запускает Publish GitHub Pages. После синхронизации запускается встроенный Pages workflow. Dev проверяется до переноса принятого SHA в main. Документация не запускает публикацию; не делать docs-only push во время активной синхронизации. Actions secret PAGES_DEPLOY_TOKEN обновляет владелец при истечении срока. Не передавать значение токена. deployment.json содержит версию и SHA исходника; после docs-only коммитов SHA может быть предыдущим при идентичном публикуемом содержимом.

## Документация
- [Регламент агента](AGENTS.md) — обязательный маршрут.
- [Интеграция и CI/CD](docs/github-integration.md), [версионность](docs/versioning.md), [проверки](docs/testing.md).
- [Архитектура](docs/architecture.md), [визуальный паспорт](docs/design-system.md), [авторский стиль](docs/author-style.md), [редакционная политика](docs/content-guide.md).
- [Известные ограничения](docs/known-issues.md), [план развития](docs/roadmap.md), [история версий](CHANGELOG.md).

## Контрольная точка 2026-12-09
Обе среды 1.0.4: Dev 12/12 исходных файлов совпадают по blob SHA; Production 9/9 неизменяемых файлов совпадают, HTML точно соответствует предусмотренному удалению редактора, два редакторских файла отсутствуют. CNAME и noindex подтверждены. Pages runs 48279462268 и 48279537353 success. Владелец ранее подтвердил HTTPS и доступность без VPN. Независимый HTTP/браузерный тест после миграции не подтверждён; проверка Git не заменяет его. Подробнее — docs/testing.md.

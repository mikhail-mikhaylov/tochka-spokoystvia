# Точка спокойствия

Текущая версия: 1.0.4 — уточнение маршрута, острова и экрана контактов. Статический сайт без сборки и внешних зависимостей. Открыть src/index.html с соседними папками или выполнить `python -m http.server 8000 --directory src` и открыть http://localhost:8000.

## Среды
- `dev` → технический репозиторий `tochka-spokoystvia-dev/main` → GitHub Pages → https://dev.nadenkamih.ru (редактор, noindex).
- `main` → `gh-pages` → GitHub Pages → https://nadenkamih.ru (без редактора, noindex до публичного запуска).

Статус: GitHub Pages, DNS Timeweb, HTTPS и доступность обеих сред подтверждены владельцем. CI/CD настроен и проверен 2026-12-09: автоматическая синхронизация и встроенные Pages deployments обеих сред успешны. Независимая HTTP-проверка нового deployment.json из чата недоступна. GitHub Pages — единственный штатный хостинг. Vercel выведен из штатной схемы 2026-12-09; проект сохранён для обратимого восстановления. Git-связь Vercel пока сохранена, автоматические сборки настроены на пропуск, Preview отключён, команда Pause Project принята API.

## Публикация
Push изменений src/**, VERSION или .github/workflows/publish-pages.yml в dev/main запускает Publish GitHub Pages. Dev публикуется автоматически; main обновляется только после приёмки dev и разрешения на Production. Для авторизации используется Actions secret PAGES_DEPLOY_TOKEN; владелец обновляет его при истечении срока. Служебный deployment.json на каждом сайте содержит версию и SHA исходника. Правила — AGENTS.md v2.3; документация — docs/.

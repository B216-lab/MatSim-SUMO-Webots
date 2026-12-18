# Сервер проверки перенесён в traffic-simulators

Этот путь сохранён для старых ссылок. Дублирующий runbook и прототип `django-app/`
удалены; поддерживается один Django-бэкенд — checker.

- [Код checker](https://github.com/B216-lab/traffic-simulators/tree/main/checker).
- [Актуальный runbook: запуск, API, авторизация и развёртывание](https://github.com/B216-lab/traffic-simulators/blob/main/checker/README.md).
- Для разработки без тяжёлых симуляторов: `make -C checker dev` из корня `traffic-simulators`.

Dev-режим поддерживает приоритетные очереди этапов, старый API загрузки/скачивания
и номерные ZIP-архивы. Требуются токены; старые данные автоматически не мигрируются.
Карты и сценарии остаются в `city-traffic-model/`, интерактивные окружения — в `docker/`
этого репозитория.

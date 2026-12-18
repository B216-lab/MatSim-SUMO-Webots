# MatSim-SUMO-Webots

Карты, сценарии Иркутска, инструменты для экспериментов и документация транспортного моделирования.

- [`city-traffic-model/`](city-traffic-model/README.md) — данные улиц, маршруты, конфигурации и скрипты экспериментов.
- [`docker/`](docker/README.md) — интерактивные окружения симуляторов для разработки и просмотра сцен.
- [`wiki/projects/traffic-sim/`](wiki/projects/traffic-sim/) — архитектура и материалы проекта.

Сайт, Django-бэкенд и HTTP-сервисы симуляторов находятся в
**[traffic-simulators](https://github.com/B216-lab/traffic-simulators)**.
Единственный поддерживаемый бэкенд — [`checker/`](https://github.com/B216-lab/traffic-simulators/tree/main/checker).
Дублирующий прототип `django-app/` из этого репозитория удалён.

Для разработки сайта без тяжёлых симуляторов выполнить из корня `traffic-simulators`:

```bash
make -C checker dev
```

Открыть http://localhost:8081, токен организатора — `dev-admin`.
Dev-режим покрывает очереди, частичные результаты, историю ZIP и старый API прототипа;
он использует заглушки. Авторизация и валидация загрузок сохраняются.
Старые данные прототипа автоматически не переносятся.
Запуск с настоящими симуляторами и развёртывание описаны в
[документации checker](https://github.com/B216-lab/traffic-simulators/blob/main/checker/README.md).

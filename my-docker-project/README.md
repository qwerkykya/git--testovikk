# Docker Network Isolation: Segregated Topology

Решение практической задачи по проектированию изолированной сетевой топологии для приложений из трёх контейнеров (`Nginx`, `Backend`, `PostgreSQL`).

## Архитектура и Топология Сетей

Использованы две изолированные bridge-сети Docker:
* `frontend_net`: связывает публичный прокси `Nginx` и `Backend`.
* `backend_net`: связывает `Backend` и базу данных `PostgreSQL`.
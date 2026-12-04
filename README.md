# Corporate Data Platform
Учебный проект по дисциплине
«Современные технологии разработки программного обеспечения». 
Текущий статус: разработка учебного прототипа.
## Цель проекта – создание корпоративной программной платформы для обработки,
хранения и анализа данных.
## Планируемые компоненты
- Git
- Docker
- Docker Compose
- Kubernetes
- CI/CD
- Apache Airflow
- MinIO
- DuckDB
- NetworkX
- Grafana
15
## Автор
Сигитова Анастасия 
## Группа
ЭУ-212
## Назначение платформы
Платформа предназначена для получения, хранения, обработки и анализа корпоративных
данных.
В рамках проекта будут последовательно реализованы контейнеризация, автоматизация
обработки данных, аналитика и мониторинг.
## Docker
Первый сервис платформы контейнеризирован с помощью Docker.
Для сборки образа используется команда:
docker build -t corporate-data-app:2.0 ./app
Для создания и запуска контейнера используется команда:
docker run -d -p 8000:8000 --name corporate-data-container-v2 corporate-data-app:2.0
После запуска сервис доступен по адресу:
http://localhost:8000
Для остановки контейнера используется команда:
docker stop corporate-data-container-v2
Для удаления остановленного контейнера используется команда:
docker rm corporate-data-container-v2
## Docker Compose
Платформа содержит многоконтейнерное приложение.
На текущем этапе используются два сервиса:
- `app` – Python-приложение;
- `db` – PostgreSQL.
Для запуска платформы:
```
docker compose up -d --build
```
Проверка состояния:
```
docker compose ps
```
Просмотр журналов:
```
docker compose logs
```
Остановка:
```
docker compose down
```
## Kubernetes
Приложение может быть развернуто в локальном Kubernetes-кластере Docker Desktop.
Манифесты находятся в каталоге
```
kubernetes/
```
Основной Deployment:
```
corporate-data-deployment
```
PostgreSQL запускается отдельно через Docker Compose:
```
docker compose up -d db
```
Запуск Kubernetes-конфигурации:
```
kubectl apply -f kubernetes/deployment.yaml
```
Проверка:
```
kubectl get pods
```
### DuckDB
- Аналитический модуль корпоративной платформы.
- Позволяет выполнять SQL-запросы к данным CSV и объектам Data Lake, рассчитывать
сводные показатели и формировать отчеты.

### NetworkX
- Графовый аналитический модуль корпоративной платформы.
- Используется для построения графовой модели организаций, городов и отраслей, анализа связей, центральности объектов и визуализации структуры сети.

## Grafana
- Для визуализации корпоративных данных используется Grafana.
- Источник данных: PostgreSQL.
- Веб-интерфейс:
```
http://localhost:3000
```
- Dashboard:
```
Corporate Data Platform – Overview
```
Конфигурация Dashboard:
```
grafana/dashboards/corporate-overview.json
```
## Технический мониторинг
Для диагностики компонентов используется Docker Compose и Python-скрипт:
```
python scripts/check_services.py
```
Скрипт проверяет состояние контейнеров и сохраняет отчет в JSON.
Документация:
```
docs/service-monitoring.md
```
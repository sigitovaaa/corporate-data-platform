# Технический мониторинг Corporate Data Platform
## Назначение
Контроль состояния контейнеров, анализ журналов и диагностика неисправностей
сервисов.
## Контролируемые компоненты
- PostgreSQL
- Apache Airflow
- RustFS
- Grafana
## Инструменты
- Docker Compose
- Docker Inspect
- Docker Logs
- Docker Stats
- Python
## Проверка состояния
```
docker compose ps -a
```
## Анализ журналов
```
docker compose logs --tail=50
```
## Мониторинг ресурсов
```
docker stats --no-stream
```
## Healthcheck
Для PostgreSQL настроена проверка готовности через pg_isready.
## Скрипт мониторинга
```
scripts/check_services.py
```
## Отчет
```
monitoring/reports/service_status.json
```
## Ограничения
Проверка состояния контейнера не гарантирует работоспособность всех функций
приложения.
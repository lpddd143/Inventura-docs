# Inventura

**Inventory management system for computer-club operations.**

Inventura is an internal web application that replaces spreadsheet-based tracking with a connected inventory system. It links individual devices, workstations, warehouse stock, replacements, transfers and audit history.

[Public project case study and interactive demo](https://vinnik.tech/projects/inventory-system) · [Public API documentation](API.md) · [Download OpenAPI JSON](openapi.json) · [Interactive Swagger page](https://lpddd143.github.io/Inventura-docs/)

## Что решает проект

- Учёт оборудования по точкам, зонам и рабочим местам.
- Запас, поставки, перемещения, замены и списание устройств.
- Стабильная идентификация физических единиц через QR.
- Сверка фактического оборудования и просмотр истории операций.
- Разграничение прав по ролям и области ответственности; вывод актуальных изменений в интерфейсе.
- Комплектации ПК и сводки для сотрудников, отвечающих за учёт.

Раньше замену устройства приходилось отражать в нескольких связанных таблицах. Теперь рабочее место, складской остаток и история операции связаны: подтверждённое изменение проходит через единый сценарий, а не через набор ручных исправлений.

## Техническая архитектура

```mermaid
flowchart LR
    A[Web interface] --> B[FastAPI]
    B --> C[Business rules and access control]
    C --> D[(PostgreSQL)]
    B --> E[WebSocket updates]
    E --> A
    C --> F[Inventory history and QR identity]
```

**Стек:** Python · FastAPI · SQLAlchemy · PostgreSQL · Alembic · HTML/CSS/JavaScript · REST · WebSocket · Docker.

При разработке я уделял внимание стабильной идентичности устройств, согласованным изменениям остатков, контролю версий, проверке прав и воспроизводимым сценариям тестирования. Публичный кейс использует синтетические данные; реальные записи сети и технические параметры инфраструктуры не раскрываются.

## Демонстрационные сценарии API

В открытом контракте описаны семь операций чтения: список точек, зон, ПК, оборудование рабочего места, рабочие места, разрешение стабильного идентификатора и формирование QR. Интерактивная документация предназначена для изучения схем и примеров, а не для отправки запросов в рабочую систему. Полный интеграционный контракт выдаётся отдельно авторизованным разработчикам.

[Открыть пользовательское руководство API](API.md) · [OpenAPI 3.1](openapi.json)

## Доступ к проекту

Здесь опубликованы только описание продукта и выборка документации с вымышленными примерами. Исходный код приложения, реальные данные, административные маршруты, параметры развёртывания и учётные данные не опубликованы. Доступ к рабочему API не предоставляется автоматически.

Разработка и сопровождение: [Nikita Vinnik](https://github.com/lpddd143) · [portfolio](https://vinnik.tech/).

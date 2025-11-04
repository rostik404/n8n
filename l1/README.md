# n8n Local Setup

Минимальная конфигурация для локального запуска n8n.

## Быстрый старт

1. Запустить n8n:
   ```bash
   docker-compose up -d
   ```

2. Открыть в браузере: http://localhost:5678

3. Создать owner account при первом запуске

## Команды

```bash
# Запуск
docker-compose up -d

# Остановка
docker-compose down

# Логи
docker-compose logs -f n8n

# Перезапуск
docker-compose restart n8n
```

## Данные

Все данные сохраняются в Docker volume `n8n_data` и доступны после перезапуска.

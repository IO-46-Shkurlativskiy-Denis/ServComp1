# Технології розроблення серверних компонентів
### Лабораторна робота 1
### Налаштування середовища, Docker Compose, Healthcheck API, керування залежностями та GitHub Actions CI
Виконав: Шкурлатівський Денис ІО-46

Створений вебзастосунок на **Python (Flask)** із системними ендпоінтами перевірки стану (`Liveness` та `Readiness`), контейнеризацією Docker та автоматичним CI-пайплайном у GitHub Actions.

## Структура проєкту

- `requirements.txt` - зафіксовані залежності проєкту.

- `views.py` - основний модуль застосунку з ендпоінтами (`/healthz/live` та `/healthz/ready`).

- `Dockerfile` - збірка мінімального Docker-образу на базі `python:3.11-slim`.

- `docker-compose.yaml` - конфігурація для локального запуску контейнера.

- `.github/workflows/ci.yml` - CI-пайплайн для статичного аналізу коду та валідації збірки.

## Вимоги для запуску

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/)

## Локальний запуск через Docker Compose

1. Клонуйте репозиторій та перейдіть у директорію проєкту:
   ```bash
   git clone https://github.com/IO-46-Shkurlativskiy-Denis/ServComp1.git
   cd ServComp1
   ```

2. Збірка образу та запуск контейнера у фоновому режимі:
   ```bash
   docker compose up -d --build
   ```

3. Перевірка статусу контейнера:
   ```bash
   docker compose ps
   ```

4. Зупинка та видалення контейнера:
   ```bash
   docker compose down
   ```

## Перевірка ендпоінтів

Після запуску сервіс доступний на порту `8081`.

Для перевірки використаємо Postman.

### Скрипти для тестування
Liveness(`GET /healthz/live`)
```
pm.test('Status 200 OK', () => pm.response.to.have.status(200));
const body = pm.response.json();
pm.test('Returned data', () => {
  pm.expect(body.status).to.eql('alive');
});
```
Readiness(`GET /healthz/ready`)
```
pm.test('Status 200 OK', () => pm.response.to.have.status(200));
const body = pm.response.json();
pm.test('Returned data', () => {
    pm.expect(body.database).to.eql('not_connected');
    pm.expect(body.status).to.eql('ready');
});
```

### Результати тестування

![Результати](postman_results.png)
![Результати2](postman_results2.png)
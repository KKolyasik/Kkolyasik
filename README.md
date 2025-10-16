# Николай Климко — Backend Python Developer

Я проектирую и пишу надёжные бэкенд-сервисы на Python, которые предсказуемо работают под нагрузкой: асинхронность, очереди, фоновые задачи, наблюдаемость и CI/CD — то, что я делаю каждый день.

- 🧭 Фокус 2025–2026: чистая архитектура, тесты, производительность, масштабирование; постепенно добавляю компоненты на Go.
- 🧪 Люблю задачи уровня системного дизайна: модель данных, транзакции, консистентность, очереди/планирование.

---

## Ключевые проекты

### 🗒 Telegram-бот «Заметки и напоминания»
**Стэк:** aiogram 3, FastAPI, Celery, Redis, PostgreSQL, SQLAlchemy, Alembic, Flower, Docker/Compose, GitHub Actions  
**Что сделал:**
- Собственный **Web Picker** времени (мини-сервис на FastAPI) вместо ручного ввода дат в чате.
- Обошёл ограничение Celery на нативный `async`: выделенный event loop в воркерах + асинхронная инициализация БД.
- Планирование напоминаний батчами через Celery Beat (до 500 задач на 15 минут), чтобы не переполнять брокер.
- Полный CI/CD и прод-развёртывание.  
**Код:** https://github.com/KKolyasik/tg-notes-bot

---

### 🍲 Социальный сервис рецептов с корзиной и PDF
**Стэк:** Python 3.9, Django 4, DRF, PostgreSQL, Django ORM, React, Docker/Compose, Nginx  
**Что сделал:**
- Короткие ссылки без внешних сервисов (Hashids) + доработки менеджеров и роутинга.
- PDF-чек-лист покупок (ReportLab) с кириллицей, переносами и пагинацией.
- CI/CD на GitHub Actions: тесты c PostgreSQL, сборка образов, деплой по SSH, Telegram-уведомления.  
**Код:** https://github.com/KKolyasik/foodgram

---

### 🥾 E-commerce для хайкинга с оплатой YooKassa
**Стэк:** Python 3.12, Django 4, DRF, PostgreSQL, React, Docker/Compose, Nginx  
**Что сделал:**
- Разделил каталог на типы товаров, сохранив общие фильтры и пагинацию.
- Интегрировал YooKassa: серверные платежи, HMAC-подпись вебхуков, автостатусы заказов.
- Корзина с размерной матрицей и гарантией уникальности `user+product+size`.  
**Код:** https://github.com/KKolyasik/hiking_shop

---

## Опыт

**Backend-разработчик, Яндекс (06.2025–08.2025)**  
Проект: **Шедулер учений** (автопланирование «хаос-учений» микросервисов)  
**Стэк:** Python 3.13, FastAPI, SQLAlchemy, PostgreSQL, Redis, Celery, Flower, Prometheus, Grafana, Alembic, Docker/Compose, pytest  
**Вклад:** API для ручного планирования, схема БД и миграции, логика автопланирования с учётом ограничений и пересечений, уведомления, постановка событий в календари. Результат — сняли с команд рутину по подбору сервисов и проверке пересечений.

---

## Технологии

**Языки и фреймворки:** Python, FastAPI, Django, Flask, DRF  
**Данные и очереди:** PostgreSQL, SQLAlchemy, Redis, RabbitMQ, Celery  
**Инфраструктура:** Docker, Docker Compose, Nginx, Linux, GitHub Actions  
**Метрики:** Prometheus, Grafana  
**Командная работа:** Git, Jira, Confluence, Agile

---

## Развитие

- LeetCode: https://leetcode.com/u/klimko_nikolya/  
- Читаю и конспектирую материалы по алгоритмам и системному дизайну; постепенно осваиваю Go для производительных компонентов.

---

## Как связаться

- Email: **nikolay@nklimko.ru**  
- Telegram: **@mikolayk**  
- GitHub: **https://github.com/KKolyasik**

---

## GitHub-карточки

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=KKolyasik&show_icons=true)  
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=KKolyasik&layout=compact)


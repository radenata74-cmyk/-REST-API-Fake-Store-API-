[README-v2.md](https://github.com/user-attachments/files/36950805/README-v2.md)
# -REST-API-Fake-Store-API-
Нагрузочное и негативное тестирование REST API (k6, Postman, Docker): выполнение SLA под пиком 200 VU, локализация и верификация краша Node.js на POST /users.
# Нагрузочное и негативное тестирование REST API (Fake Store API + Grafana k6)

Учебный QA-проект по проведению полного цикла нагрузочного тестирования (Smoke, Baseline, Peak Load), локализации критического сбоя сервера (`Crash` при невалидном `POST /users`), внедрению валидации и проведению ретеста на базе `fake-store-api`, **Grafana k6**, **Postman** и **Docker**.

## Стек и окружение
* **Объект тестирования:** `fake-store-api` (Node.js + Express, порт `8765`)
* **База данных:** MongoDB (внутренняя Docker-сеть `fake-store-api-master_default`)
* **Генератор нагрузки:** Grafana k6 (официальный Docker-образ `grafana/k6`)
* **API-тестирование:** Postman Collection v2.1
* **Трекер задач:** Jira / YouTrack

---

## Структура репозитория
```text
├── smoke.js                                          # Дымовой прогон (3 VU, 1 мин)
├── baseline.js                                       # Эталонный замер (70 VU, 6.5 мин)
├── peak.js                                           # Пиковый прогон (ступенчатый разгон до 200 VU, 17 мин)
├── negative_stress.js                                # Смешанный негативный стресс-тест (20 VU ошибок + 30 VU валидного трафика)
├── fake_store_negative_tests.postman_collection.json # Коллекция негативных автотестов для Postman
├── NEGATIVE_CHECKLIST.md                             # Чек-лист негативных проверок и ретеста (классы эквивалентности, протокол, нагрузка)
├── LOAD_TEST_REPORT-v2.md                            # Финальный отчет с метриками и таблицей «ДО / ПОСЛЕ исправления»
└── README.md                                         # Инструкция по развертыванию и запуску тестов
```

---

## Быстрый старт

### 1. Запуск стенда
Поднимите контейнеры приложения и базы данных из корня проекта:
```powershell
docker compose up -d
```
Проверьте статус контейнеров (оба должны быть в состоянии `Up`):
```powershell
docker ps
```

### 2. Наполнение базы тестовыми данными (Seed)
Запишите в MongoDB пул из 10 тестовых пользователей (`user1`..`user10`) и 20 товаров (`id: 1..20`), чтобы запросы виртуальных пользователей не упирались в одни и те же записи:
```powershell
docker compose exec -T db mongosh -u root -p example --authenticationDatabase admin fake_store --eval "for(var i=1;i<=10;i++){db.users.insertOne({id:i,email:'user'+i+'@example.com',username:'user'+i,password:'secret'+i})}; for(var j=1;j<=20;j++){db.products.insertOne({id:j,title:'Product '+j,price:10*j,category:'electronics'})}; print('OK')"
```

---

## Запуск нагрузочных тестов (k6)

Все тесты запускаются внутри внутренней Docker-сети проекта (`--network fake-store-api-master_default`), обращаясь напрямую к контейнеру `http://app:8765`.

### 1. Дымовой прогон (Smoke Test — 3 VU, 1 мин)
Проверка доступности эндпоинтов, авторизации и статус-кодов под минимальной нагрузкой:
```powershell
docker run --rm -i --network fake-store-api-master_default -v "${PWD}:/scripts" -e BASE_URL=http://app:8765 grafana/k6 run /scripts/smoke.js
```

### 2. Эталонный замер (Baseline — 70 VU, 6 мин 30 сек)
Снятие базовых метрик (`p95`, `Error Rate`, `RPS`) при 35% от пиковой нагрузки:
```powershell
docker run --rm -i --network fake-store-api-master_default -v "${PWD}:/scripts" -e BASE_URL=http://app:8765 grafana/k6 run --summary-export=/scripts/baseline_summary.json /scripts/baseline.js
```

### 3. Пиковый прогон (Peak Load — до 200 VU, 17 мин)
Ступенчатый разгон (50 VU -> 200 VU) и удержание пиковой нагрузки 10 минут в миксе `20% POST /auth/login`, `55% GET /products`, `25% POST /carts`:
```powershell
docker run --rm -i --network fake-store-api-master_default -v "${PWD}:/scripts" -e BASE_URL=http://app:8765 grafana/k6 run --summary-export=/scripts/peak_summary.json /scripts/peak.js
```

---

## Негативное тестирование и ретест

### 1. Смешанный негативный стресс-тест (k6)
Запускает 20 VU с невалидными запросами (`POST /users` с битым JSON, пустыми полями, неверными типами данных, неверным `Content-Type`) параллельно с 30 VU легитимного трафика:
```powershell
docker run --rm -i --network fake-store-api-master_default -v "${PWD}:/scripts" -e BASE_URL=http://app:8765 grafana/k6 run /scripts/negative_stress.js
```

### 2. Автотесты в Postman
1. Откройте **Postman** -> **Import** -> выберите файл `fake_store_negative_tests.postman_collection.json`.
2. Убедитесь, что переменная коллекции `base_url` задана как `http://localhost:8765`.
3. Запустите коллекцию через **Collection Runner**: автотесты проверят возврат клиентских кодов (`400`, `415`, `422`), отсутствие стектрейса Node.js в теле ответа и время отклика `< 300 мс`.

---

## Итоговые показатели (SLA и ретест)
* **Пиковая нагрузка (200 VU, ~153.6 RPS):** `p(95) = 8.92 мс` (норма `<= 300 мс`), `Error Rate = 0.00%` (156 664 запроса).
* **Ретест устойчивости после исправления валидации:** `100.00%` успешных проверок (15 345 из 15 345), `0.00%` ошибок на фоновом валидном трафике (`p(95) = 11.61 мс`), 0 рестартов контейнера.

Подробный отчет со сравнительными таблицами «ДО / ПОСЛЕ исправления» доступен в файле `LOAD_TEST_REPORT-v2.md`.

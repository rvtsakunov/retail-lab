# Учебный магазин RV School в Docker

Стенд для модуля «Docker для тестировщика»: интернет-магазин из 11 контейнеров. Нужен Docker Desktop (Windows – с WSL2) и 8 ГБ оперативной памяти.

Магазин – [AWS Retail Store Sample App](https://github.com/aws-containers/retail-store-sample-app) v1.6.3 (лицензия MIT-0) без изменений в коде. Мы добавили только служебный контейнер `lab`: он создаёт фоновый трафик, хранит задания и проверяет ваши автотесты.

## Запуск

```bash
git clone https://github.com/rvtsakunov/retail-lab.git
cd retail-lab
docker compose up -d
```

Первый запуск скачивает образы (около 3 ГБ) – это несколько минут. Стенд готов, когда в логе `lab` появится строка «стенд готов»:

```bash
docker compose logs lab
```

| Что | Адрес |
|---|---|
| Сайт магазина | http://localhost:8888 |
| API каталога | http://localhost:8081/catalog/products |
| API корзины | http://localhost:8082/carts/{customerId} |

Остановить – `docker compose down`, остановить и удалить все данные – `docker compose down -v`.

## Стенды с ошибками

Папка `broken/` – варианты стенда с ошибкой. Запуск – вместе с основным файлом:

```bash
docker compose -f compose.yaml -f broken/06.yaml up -d
```

Вернуть нормальный стенд – `docker compose up -d`. Задания к каждому варианту – в уроках.

## Автотесты

Шаблоны проектов с автотестами для этого стенда:

- Python – [retail-autotests-python](https://github.com/rvtsakunov/retail-autotests-python)
- Java – [retail-autotests-java](https://github.com/rvtsakunov/retail-autotests-java)

## Если что-то не запускается

- `docker compose ps` – какие контейнеры не поднялись, `docker compose logs <сервис>` – почему.
- Порт 8888, 8081 или 8082 занят другой программой – поменяйте левую часть в `ports:` в `compose.yaml` (например, `9888:8080`).
- Мало памяти – закройте лишние программы; в Docker Desktop в настройках Resources дайте Docker не меньше 4 ГБ.

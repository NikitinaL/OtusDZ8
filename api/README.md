# ДЗ 8 — Тестирование REST API WishList

## Что здесь

- `test-plan.md` — тест-план: цели, перечень эндпоинтов, позитивные и негативные сценарии
- `postman/Wishlist_API.postman_collection.json` — коллекция Postman (34 запроса с assertions)
- `soapui/Wishlist-REST-soapui-project.xml` — проект SOAP UI (REST): интерфейс API + тест-сьют
- `report.md` — отчёт о результатах тестирования и найденных несоответствиях

## Стенд

- Base URL: `https://api.wishlist.otus.kartushin.su`
- Swagger UI: `https://api.wishlist.otus.kartushin.su/swagger-ui/index.html`
- OpenAPI (raw JSON): `https://api.wishlist.otus.kartushin.su/v3/api-docs`
- Авторизация: JWT Bearer-токен из `POST /api/auth/login`

## Как запустить коллекцию

1. Postman → Import → выбрать `postman/Wishlist_API.postman_collection.json`
2. Открыть коллекцию «WishList API» → вкладка **Run** (Collection Runner)
3. Run WishList API — запросы выполнятся по порядку

Коллекция самодостаточна: в папке «0. Setup» регистрируются два
уникальных пользователя (суффикс от `Date.now()`), логинится, сохраняются
токены и id; позитивные сценарии создают список желаний и подарок,
в конце всё созданное удаляется. Повторный прогон без ручных правок возможен.

Тесты с пометкой `BUG-xx` в названии фиксируют фактическое поведение API,
отличающееся от ожидаемого. Расшифровка каждого BUG — в `report.md`.

## SOAP UI

Проект: `soapui/Wishlist-REST-soapui-project.xml` (формат SoapUI 5.x).

1. Установите SoapUI Open Source: https://www.soapui.org/downloads/
2. File → Open Project → выбрать `soapui/Wishlist-REST-soapui-project.xml`
3. В дереве проекта: Wishlist REST → Test Suites → Wishlist API tests
4. Запустить тест-кейсы (зелёный треугольник):
    - **TC-01** — позитивный: регистрация уникального пользователя (имя
      генерирует Groovy-шаг), логин, извлечение JWT, создание списка
      желаний, получение списков. Assertions: коды 200, наличие токена
      и созданного списка в ответах
    - **TC-02** — негативный: логин с неверным паролем (фиксирует BUG-02:
      фактический 403 вместо ожидаемого 401)

TC-01 самодостаточен: данные генерируются при каждом запуске,
ручная подготовка не нужна.

## Результаты прогона (2026-12-13)

Все 34 запроса выполнены, assertions пройдены. Найдено 10 несоответствий
спецификации и REST-стандартам, включая уязвимость IDOR —
подробности в `report.md`.
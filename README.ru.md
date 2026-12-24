[English version](README.md)

# ShareIt

Сервис для совместного использования вещей. Владелец размещает объявление и подтверждает бронирования. Пользователь ищет доступную вещь, выбирает срок и после завершения подтверждённой брони может оставить отзыв. Если подходящей вещи ещё нет, её можно запросить на общей доске.

```mermaid
flowchart LR
    Client[Клиент] -->|8080| Gateway[Шлюз]
    Gateway -->|Проверенные запросы · 9090| API[Сервер ShareIt]
    API --> People[Пользователи]
    API --> Items[Вещи и запросы]
    API --> Bookings[Бронирования и отзывы]
    People & Items & Bookings --> DB[(PostgreSQL или H2)]
    classDef edge fill:#e2ecff,stroke:#4267b2,color:#163267
    classDef store fill:#dcf4eb,stroke:#268267,color:#124737
    class Gateway,API edge
    class DB store
```

## Локальный запуск

Нужны JDK 21 и Maven 3.9. В корне проекта выполните `mvn verify`. Maven запустит тесты и соберёт оба приложения на Spring Boot 3.5.9. Затем в отдельных терминалах запустите сначала сервер, потом шлюз.

```sh
java -jar server/target/shareit-server-0.0.1-SNAPSHOT.jar --spring.profiles.active=h2 --server.address=127.0.0.1
```

```sh
java -jar gateway/target/shareit-gateway-0.0.1-SNAPSHOT.jar --server.address=127.0.0.1
```

Профиль H2 хранит данные в памяти до остановки сервера. Для постоянного хранения в профиле по умолчанию используется PostgreSQL. Перед подключением отдельной базы проверьте [настройки сервера](server/src/main/resources/application.properties) и [схему](server/src/main/resources/schema.sql).

## Как проверить бронирование

Запросы отправляйте через [шлюз](http://127.0.0.1:8080/users). [Swagger UI](http://127.0.0.1:9090/swagger-ui/index.html) и [спецификацию OpenAPI](http://127.0.0.1:9090/v3/api-docs) отдаёт сервер.

```sh
curl -X POST http://127.0.0.1:8080/users -H "Content-Type: application/json" -d '{"name":"Owner","email":"owner@example.com"}'
```

Создайте второго пользователя с другой почтой. Для действий в таблице передавайте идентификатор нужного участника в заголовке `X-Sharer-User-Id`. Сам заголовок не подтверждает личность.

| Участник | Запрос | Результат |
| --- | --- | --- |
| Владелец | `POST /items` | Публикация вещи с названием, описанием и признаком доступности. |
| Пользователь | `GET /items/search?text=drill` | Поиск доступных вещей по названию и описанию без учёта регистра. |
| Пользователь | `POST /bookings` | Бронирование по идентификатору вещи и датам начала и окончания. |
| Владелец | `GET /bookings/owner?state=WAITING` | Список заявок на свои вещи, ожидающих решения. |
| Владелец | `PATCH /bookings/{id}?approved=true` | Подтверждение заявки. Для отказа передайте `false`. |
| Пользователь | `POST /items/{id}/comment` | Отзыв после окончания бронирования. |
| Любой участник | `POST /requests` · `GET /requests/all` | Запрос нужной вещи или просмотр чужих запросов. |

## Где искать реализацию

- [Шлюз](gateway/src/main/java/ru/practicum/shareit) проверяет входные данные и передаёт HTTP-запросы.
- [Сервер](server/src/main/java/ru/practicum/shareit) проверяет права участников и правила бронирования, работает с базой через Spring Data JPA.
- [Тесты шлюза](gateway/src/test) и [сервера](server/src/test) проверяют DTO, сервисы, контроллеры и интеграционные сценарии.

[Лицензия MIT](LICENSE)

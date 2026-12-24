[Русская версия](README.ru.md)

# ShareIt

A two-service Java API for lending items. Owners list equipment and approve booking requests. Borrowers search available listings, reserve a time slot and comment after an approved booking ends. A separate request board lets users ask for an item that has yet to be listed.

```mermaid
flowchart LR
    Client[HTTP client] -->|8080| Gateway[Gateway]
    Gateway -->|Validated requests · 9090| API[ShareIt server]
    API --> People[Users]
    API --> Items[Items & requests]
    API --> Bookings[Bookings & comments]
    People & Items & Bookings --> DB[(PostgreSQL or H2)]
    classDef edge fill:#e2ecff,stroke:#4267b2,color:#163267
    classDef store fill:#dcf4eb,stroke:#268267,color:#124737
    class Gateway,API edge
    class DB store
```

## Run a local demo

Use JDK 21 and Maven 3.9. From the repository root, run `mvn verify` to test and package both Spring Boot 3.5.9 services. Start the server and gateway in separate terminals, in that order.

```sh
java -jar server/target/shareit-server-0.0.1-SNAPSHOT.jar --spring.profiles.active=h2 --server.address=127.0.0.1
```

```sh
java -jar gateway/target/shareit-gateway-0.0.1-SNAPSHOT.jar --server.address=127.0.0.1
```

The H2 profile stores data in memory for the lifetime of the server. The default profile uses PostgreSQL. See [server settings](server/src/main/resources/application.properties) and [schema](server/src/main/resources/schema.sql) before configuring a persistent instance.

## Try the booking flow

Send requests through the [gateway](http://127.0.0.1:8080/users). The [interactive API reference](http://127.0.0.1:9090/swagger-ui/index.html) and [OpenAPI document](http://127.0.0.1:9090/v3/api-docs) run on the server.

```sh
curl -X POST http://127.0.0.1:8080/users -H "Content-Type: application/json" -d '{"name":"Owner","email":"owner@example.com"}'
```

Create a second user with a different email. Use the returned IDs in the `X-Sharer-User-Id` header for the relevant role. The header identifies a user and does not authenticate them.

| Role | Request | Result |
| --- | --- | --- |
| Owner | `POST /items` | Publish an item with a name, description and availability. |
| Borrower | `GET /items/search?text=drill` | Match available items by name or description, ignoring case. |
| Borrower | `POST /bookings` | Submit an item ID and a future start and end time. |
| Owner | `GET /bookings/owner?state=WAITING` | Review requests for the owner's items. |
| Owner | `PATCH /bookings/{id}?approved=true` | Approve a request. Use `false` to decline. |
| Borrower | `POST /items/{id}/comment` | Comment after the booking ends. |
| Either | `POST /requests` · `GET /requests/all` | Ask for an item or browse other users' requests. |

## Code map

- [Gateway](gateway/src/main/java/ru/practicum/shareit) validates input and forwards HTTP requests.
- [Server](server/src/main/java/ru/practicum/shareit) handles permissions, booking rules and persistence with Spring Data JPA.
- [Gateway tests](gateway/src/test) and [server tests](server/src/test) cover DTOs, services, controllers and integration scenarios.

[MIT license](LICENSE)

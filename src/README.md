# src/ — Spring Boot application

**In one sentence:** a small REST service that stores and returns currency exchange rates in MySQL.

## Stack

Java 17, Spring Boot 3.2.2, Spring Data JPA, Spring Web, Lombok and the MySQL connector. Built with Gradle 8.5 (see `build.gradle`).

## Layout

```
src/
├── main/
│   ├── java/com/example/springbootmysqleks/
│   │   ├── SpringbootMysqlEksApplication.java   application entry point
│   │   ├── controller/ExchangeRateController.java   HTTP endpoints
│   │   ├── service/ExchangeRateService.java         business logic
│   │   ├── repository/ExchangeRateRepository.java   database access (Spring Data JPA)
│   │   └── model/ExchangeRate.java                  the database entity
│   └── resources/application.properties         database and JPA settings
└── test/java/.../SpringbootMysqlEksApplicationTests.java   one context-load test
```

## Endpoints

| Method and path | Behaviour |
|---|---|
| `GET /` | Returns `up`. The Kubernetes readiness probe calls this |
| `GET /getAmount?sourceCurrency=USD&targetCurrency=INR` | Returns the stored amount for the pair, or `0` if no rate exists |
| `POST /addExchangeRate` | Saves an exchange rate from a JSON body |

Example body for `POST /addExchangeRate`:

```json
{ "sourceCurrency": "USD", "targetCurrency": "INR", "amount": 83.2 }
```

`transactionId` is generated and `lastUpdated` is optional.

## Database

The `ExchangeRate` entity maps to a table named `exchange-rate`. With `spring.jpa.hibernate.ddl-auto=update`, Hibernate creates or alters the table on startup. `createDatabaseIfNotExist=true` is set in the JDBC URL. SQL statements are logged because `spring.jpa.show-sql` is on.

`application.properties` reads these environment variables when you run the app directly:

| Variable | Meaning |
|---|---|
| `MYSQL_HOSTNAME` | Database host |
| `MYSQL_PORT` | `3306` |
| `MYSQL_DATABASE` | Database name |
| `MYSQL_USERNAME` | Database user |
| `MYSQL_PASSWORD` | Database password |

In Kubernetes the Deployment overrides these with `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD`.

## Build and run

From the repository root:

```bash
./gradlew --version                   # expect Gradle 8.5 and Java 17
./gradlew clean assemble              # builds build/libs/springboot-mysql-eks.jar, skips tests
export MYSQL_HOSTNAME=<host> MYSQL_PORT=3306 MYSQL_DATABASE=<db> MYSQL_USERNAME=<user>
read -rsp "Database password: " MYSQL_PASSWORD; echo; export MYSQL_PASSWORD
./gradlew bootRun                     # starts on port 8080
curl http://localhost:8080/           # expect: up
```

`./gradlew build` also runs the test, which starts the full application context and therefore **needs a reachable database**. `clean assemble` does not run it.

## Common problems

| Symptom | Likely cause |
|---|---|
| `GradleWrapperMain` error | Wrapper files are incomplete. Regenerate with `gradle wrapper --gradle-version 8.5` |
| Fails to start with a connection error | The `MYSQL_*` variables are not set in this shell, or the host is unreachable |
| `./gradlew build` fails on the test | No database is reachable. Use `clean assemble`, or provide one |

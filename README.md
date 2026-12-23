# Feira & Office

🇬🇧 English · [🇵🇹 Português](README.pt.md)

> JavaFX desktop application for a stationery business: a shop for customers and a back office for stock, orders and SEPA payments.

> Formerly `Sheets and Picks`; the Gradle project keeps that name.

| | |
|---|---|
| **Context** | CTESP — Agile Software Development |
| **Year** | 2023/24 |
| **Team** | Group 2, Scrum with 6 sprints |
| **Stack** | Java 19 · JavaFX · Gradle · SQL Server (JDBC) · REST client (Jackson) · XML/XSD · JUnit 5 |

![Use case diagram](Docs/Caso%20De%20Uso%20-%20Feira%26Office.png)

## What this project shows
- One desktop client over two data sources: a **REST API** for products, customers and orders, and **SQL Server** for users, stock and payments.
- **XML validated against XSD**: supplier order confirmations are imported, and SEPA credit and debit files are generated.
- **Scrum** over a semester, with sprint plannings, retrospectives and a UAT test plan.

## Features
- **Customers**: register, sign in, browse products, fill a cart and place orders.
- **Staff**: sign in with a role (admin, operator, supplier), manage users, confirm or reject received stock, manage orders and products.
- **Payments**: SEPA credit and debit files per supplier, validated before use.

## Structure
| Path | Content |
|---|---|
| `SheetsAndPicks/src/main/java/com/example/Feira_and_Office/` | Customer shop |
| `SheetsAndPicks/src/main/java/com/example/sheetsandpicks/` | Back office |
| `SheetsAndPicks/src/main/java/com/example/util/` | REST API client and shared models |
| `SheetsAndPicks/src/main/*.xsd` | Order confirmation and SEPA schemas |
| `Docs/` | Diagrams, sprint documents, UAT plan |

## Running
Compiles with JDK 21 (`./gradlew compileJava`). To use it you also need the two services below, which are not part of this repository.

| Variable | Meaning |
|---|---|
| `SHEETS_DB_URL` | Full JDBC URL of the SQL Server database |
| `EG2_API_USER`, `EG2_API_PASSWORD` | Credentials of the REST API |

```bash
cd SheetsAndPicks
./gradlew run
```

## Notes
- The database script is not included, so the back office cannot be started from this repository alone.
- The tests call the real API and database, so they fail without those services.
- XSD paths are hardcoded, so XML validation depends on the working directory.

## Documentation
- [Architecture and known issues](Docs/ARCHITECTURE.md) (describes an earlier version of the back office)
- [Setup](Docs/SETUP.md)
- [UAT test plan (Portuguese)](Docs/UAT%20Test%20Plan.pdf)

# 💼 Rasyonet Internship — Technical Assessment

**Programme:** Software Engineering Internship

**Focus:** Backend Development (.NET 6+)

**Level:** Senior Students & Recent Graduates with little to no experience (max. 1 year post-graduation)

---

## Overview

Welcome to our technical assessment. This task evaluates your ability to build a well-structured backend application using modern .NET technologies integrated with real-world financial data.

There is no single correct solution. We are interested in **how you think**, **how you structure your code**, and **the decisions you make and why**.

---

## Data Source

Use one of the following free public financial APIs. Choose whichever fits your idea best:

| API | Coverage | Free Tier | Link |
|---|---|---|---|
| **Alpha Vantage** | Stocks, Forex, Crypto, Technical Indicators | 25 req/day | [alphavantage.co](https://www.alphavantage.co) |
| **Finnhub** | Stocks, Forex, Crypto, News, Fundamentals | 60 req/min | [finnhub.io](https://finnhub.io) |

> Both require a free API key — registration takes under a minute, no credit card needed.
> You are not limited to this list. If you prefer another reputable free financial API, you may use it — just document your choice in the README.

---

## Task

Build a **Financial Data Tracker** using .NET 6 or later. The application should:

- **Fetch** financial data from your chosen external API
- **Store** relevant data in a local database
- **Expose** a RESTful API for interacting with the stored data
- **Provide** at least one meaningful analytical or aggregation view (e.g., top N stocks by growth, average price over time, simple portfolio total value)

The domain is intentionally open-ended — a stock watchlist, currency rate tracker, portfolio snapshot, or anything similar is acceptable, as long as it satisfies the requirements below.

> 💡 Think about what a simple internal tool at a traditional finance company might look like.

---

## Requirements

### 🔴 Must Have

- .NET 6 or later (Web API project)
- At least one external financial API integration
- At least one analytical/aggregation use case
- Data persisted in a database — SQLite, SQL Server / LocalDB, or MongoDB (at least one core entity (e.g., Stock, Currency))
- Clean RESTful API endpoints (3–5 REST endpoints, CRUD + aggregation is sufficient)
- OOP principles followed throughout the codebase
- Use at least one design pattern where it naturally fits. Avoid forcing patterns unnecessarily.
  - Add an **inline comment** where it is used, naming the pattern and briefly explaining why you chose it
  - Examples *(not limited to)*: Repository, Strategy, Decorator, Factory, Observer, Builder, CQRS
- Swagger / OpenAPI enabled and functional
- `README.md` covering: project purpose, API and database choice, setup & run instructions, and design pattern explanation
- ⛔ Project must compile and run — **compile errors mean immediate disqualification**

### 🟡 Not Stated, But Evaluated

These will be assessed silently during code review:

- Error handling — meaningful HTTP status codes, no raw exceptions exposed to the client
- Code quality — naming, readability, no dead code
- Project structure — logical layer separation (Controllers, Services, Repositories, Models, DTOs)
- Separation of concerns — business logic must not live in controllers
- Git commit history — a single commit is a 🚩 red flag

### 🟢 Bonus

- ⭐ Frontend using React, Angular, Blazor, or MVC
- ⭐ Include at least 1–2 meaningful unit tests (xUnit or NUnit) — quality over quantity
- ⭐ Additional design patterns, each commented and justified
- 🐳 **Docker support** — a working `Dockerfile` and/or `docker-compose.yml` that runs the application with a single command

---

## Submission

1. Create a **public GitHub repository**
2. Share the link before the deadline
3. Do **not** commit sensitive data (API keys, credentials) — use environment variables or `appsettings` placeholders

> Your commit history is part of the evaluation. Incremental, meaningful commits are expected.

---

## Final Notes

- No enforced architecture — but your choices must make sense
- A small, clean, well-structured solution is preferred over a large, complex one.
- If you made a trade-off or left something incomplete, **write it in your README** — this is a positive signal
- Treat this as if you were shipping a small internal tool to a real team

**Good luck! 🚀**

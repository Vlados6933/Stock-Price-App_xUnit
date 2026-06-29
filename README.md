# 📈 StockPriceApp

A web application for real-time stock price tracking and simulated stock trading, built on **ASP.NET Core 9.0 (MVC)** with a layered architecture and integration with the **Finnhub API**.

The app lets you browse stocks, watch a live-updating price chart (via WebSocket), place virtual buy/sell orders, and export your order history as a PDF.

---

## 🧭 Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Requirements](#-requirements)
- [Installation & Running](#-installation--running)
- [Configuring the Finnhub API Key](#-configuring-the-finnhub-api-key)
- [Database Setup](#-database-setup)
- [Configuration](#-configuration)
- [Application Routes](#-application-routes)
- [Logging](#-logging)
- [PDF Export](#-pdf-export)
- [Testing](#-testing)
- [License](#-license)

---

## ✨ Features

- 🔍 **Explore** — a list of stocks filtered to the "Top 25 popular" set, or all US-exchange tickers (`exchange=US`) fetched from Finnhub.
- 💹 **Realtime price chart** — the quote updates via a WebSocket subscription to `wss://ws.finnhub.io` and is visualized with Chart.js.
- 🛒 **Virtual trading** — place **Buy/Sell** orders with server-side validation of quantity (1–100,000 shares) and price (1–10,000) via `DataAnnotations` and custom `IValidatableObject` checks (the order date cannot be earlier than Jan 1, 2000).
- 📜 **Order history** — separate lists of buy and sell positions with trade amount calculated as `TradeAmount = Price × Quantity`.
- 🧾 **PDF order export** — generates a PDF document containing all orders (landscape orientation, 20 mm margins) via Rotativa + wkhtmltopdf.
- 🧩 **Stock detail ViewComponent** — the `SelectedStock` component loads the company profile (logo, industry, exchange) and the current price.
- 🪵 **Structured logging** — Serilog writing to the console and to Seq, plus HTTP request/response logging.
- ⚠️ **Global error handling** — a custom `ExceptionHandlingMiddleware` logs unhandled exceptions, while in the Production environment the user is shown the `/Error` page.

---

## 🏗 Architecture

The project follows **Clean/Onion Architecture** principles, with responsibilities cleanly separated into individual `.csproj` libraries inside a single solution file:

```
┌─────────────────────────────────────────────┐
│                StockPriceApp                 │  ← Presentation (MVC, Controllers, Views, Razor, JS)
├─────────────────────────────────────────────┤
│  Service          │  ServiceContracts        │  ← Business logic + DTOs + service interfaces
├─────────────────────────────────────────────┤
│  Repositories      │  RepositoryContracts     │  ← Data access (EF Core / Finnhub HTTP) + interfaces
├─────────────────────────────────────────────┤
│  Entities           │  Models                 │  ← DB entities (EF Core) and view/DTO models for the UI
└─────────────────────────────────────────────┘
```

Dependency rule: upper layers depend only on the contracts (interfaces) of the lower layers, and concrete implementations are wired up via **Dependency Injection** in `Program.cs`:

```csharp
builder.Services.AddScoped<IStocksService, StocksService>();
builder.Services.AddScoped<IFinnhubService, FinnhubService>();
builder.Services.AddScoped<IStocksRepository, StocksRepository>();
builder.Services.AddScoped<IFinnhubRepository, FinnhubRepository>();
```

This makes it easy to swap implementations in tests (see [Testing](#-testing)) — for example, `FinnhubRepository` is mocked with `Moq` so integration tests never make real calls to the external API.

---

## 🛠 Tech Stack

| Category            | Technology                                                                 |
|----------------------|-----------------------------------------------------------------------------|
| Platform             | .NET 9.0 / ASP.NET Core MVC                                                  |
| Database             | Microsoft SQL Server (LocalDB by default) + Entity Framework Core 9        |
| External API         | [Finnhub.io](https://finnhub.io/) — REST (company profile, quote, stock list, search) and WebSocket (realtime price) |
| Logging              | Serilog (Console sink, Seq sink, `FromLogContext` enrichment)              |
| PDF generation        | Rotativa.AspNetCore (a wrapper around `wkhtmltopdf`)                       |
| Frontend             | Razor Views (`.cshtml`), jQuery, Chart.js, Font Awesome                    |
| Testing              | xUnit, Moq, AutoFixture, Microsoft.AspNetCore.Mvc.Testing, EF Core InMemory |

---

## 📁 Project Structure

```
StockPriceAppSolution/
│
├── StockPriceApp/                  # Web project (entry point)
│   ├── Controllers/                # HomeController, StocksController, TradeController
│   ├── Filters/ActionFilters/      # Buy/SellOrderActionFilter — server-side validation + order date
│   ├── Middleware/                 # ExceptionHandlingMiddleware
│   ├── Models/                     # View models (Stock, StockTrade, Orders)
│   ├── ViewComponents/             # SelectedStockViewComponent
│   ├── Views/                      # Razor pages (Explore, Trade/Index, Trade/Orders, OrdersPDF...)
│   ├── wwwroot/                    # CSS, JS (ChartScript.js, FinnhubScript.js), Rotativa (wkhtmltopdf.exe)
│   ├── Program.cs                  # Composition root, DI, middleware pipeline
│   ├── TradingOptions.cs           # Default options (symbol, quantity, top-25 stocks)
│   ├── appsettings.json            # Configuration (connection string, Serilog, TradingOptions)
│   └── StockPriceApp.csproj
│
├── Service/                        # Business logic
│   ├── StocksService.cs            # Creating/fetching Buy/Sell orders
│   ├── FinnhubService.cs           # Proxy to IFinnhubRepository
│   └── Helpers/ValidationHelper.cs # Model validation via DataAnnotations
│
├── ServiceContracts/                # Service interfaces + DTOs (BuyOrderRequest/Response, SellOrderRequest/Response, IOrderResponse)
│
├── Repositories/                    # Data access implementation
│   ├── StocksRepository.cs         # Order CRUD via EF Core (ApplicationDbContext)
│   └── FinnhubRepository.cs        # HTTP calls to the Finnhub REST API
│
├── RepositoryContracts/             # Repository interfaces (IStocksRepository, IFinnhubRepository)
│
├── Entities/                         # EF Core entities and migrations
│   ├── BuyOrder.cs / SellOrder.cs
│   ├── ApplicationDbContext.cs
│   └── Migrations/                  # Initial migration (creates the BuyOrders, SellOrders tables)
│
├── Models/                           # Plain display DTOs (Stock, StockTrade)
│
├── StockPriceAppTest/                # Unit and integration tests
│   ├── StocksServiceTest.cs
│   ├── StocksControllerTest.cs
│   ├── TradeControllerIntegrationTest.cs
│   └── CustomWebApplicationFactory.cs
│
└── StockPriceAppSolution.sln
```

---

## ✅ Requirements

Before running the app, make sure you have:

- [.NET SDK 9.0](https://dotnet.microsoft.com/download/dotnet/9.0) or newer
- Microsoft SQL Server **or** [SQL Server LocalDB](https://learn.microsoft.com/sql/database-engine/configure-windows/sql-server-express-localdb) (used by default in `appsettings.json`)
- A free [Finnhub](https://finnhub.io/register) API key
- *(optional)* [Seq](https://datalust.co/seq) to view structured logs at `http://localhost:5341`
- *(optional)* Visual Studio 2022/2026 or Rider — the project is set up as a `.sln` targeting .NET 9

> ⚠️ **Important note on PDF export**: the project uses `Rotativa.AspNetCore`, which calls the bundled `wwwroot/Rotativa/wkhtmltopdf.exe`. This is a **Windows executable** — the "Download as PDF" feature, as shipped, is designed to run on Windows. For Linux/macOS you'll need to replace this binary with the appropriate native `wkhtmltopdf` build for your OS.

---

## 🚀 Installation & Running

### 1. Clone the repository

```bash
git clone <REPOSITORY_URL>
cd StockPriceApp/StockPriceAppSolution
```

### 2. Configure the Finnhub API key

See the [Configuring the Finnhub API Key](#-configuring-the-finnhub-api-key) section below — without this step the app won't be able to fetch any quote data.

### 3. Apply the database migrations

```bash
cd Entities
dotnet ef database update --startup-project ../StockPriceApp
```

### 4. Run the application

```bash
cd ../StockPriceApp
dotnet run
```

The app will start on the address configured in `Properties/launchSettings.json`:

```
http://localhost:5200
```

The browser will open automatically (`launchBrowser: true`); the default environment is `Development`.

---

## 🔑 Configuring the Finnhub API Key

Quotes, company profiles, the stock list, and realtime price updates over WebSocket are all sourced from [Finnhub.io](https://finnhub.io/). The API key is read from configuration under the key **`FinnhubToken`** (see `FinnhubRepository.cs` and `TradeController.cs`), but it is **not stored** in `appsettings.json` — this is intentional, so the secret never ends up in version control.

The project already includes a `UserSecretsId` in `StockPriceApp.csproj`, so the recommended approach is **.NET User Secrets**:

```bash
cd StockPriceAppSolution/StockPriceApp
dotnet user-secrets set "FinnhubToken" "YOUR_API_KEY"
```

Alternative approaches (e.g. for CI/CD or containers) — an environment variable:

```bash
# Windows (PowerShell)
$env:FinnhubToken="YOUR_API_KEY"

# Linux/macOS
export FinnhubToken="YOUR_API_KEY"
```

You can register a free key at [finnhub.io/register](https://finnhub.io/register).

---

## 🗄 Database Setup

By default, the connection string in `appsettings.json` points to a local **SQL Server LocalDB** instance:

```json
"ConnectionStrings": {
  "DefaultConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=StockMarketDatabase;Integrated Security=True;..."
}
```

Change it to a full SQL Server / Azure SQL instance if needed. The database schema is created via the existing EF Core migration `Initial`, which creates two tables:

- **BuyOrders** (`BuyOrderID`, `StockSymbol`, `StockName`, `DateAndTimeOfOrder`, `Quantity`, `Price`)
- **SellOrders** (same structure)

Apply the migrations:

```bash
dotnet ef database update --project Entities --startup-project StockPriceApp
```

> In the test environment (`ASPNETCORE_ENVIRONMENT=Test`), `ApplicationDbContext` connects to an **EF Core In-Memory Database** instead of SQL Server — no real database is required to run the tests (see `CustomWebApplicationFactory.cs` and `Program.cs`).

---

## ⚙️ Configuration

The main configurable parameters live in `appsettings.json`, under the `TradingOptions` section:

```json
"TradingOptions": {
  "DefaultStockSymbol": "MSFT",
  "DefaultOrderQuantity": 100,
  "Top25PopularStocks": "AAPL,MSFT,AMZN,TSLA,GOOGL,GOOG,NVDA,BRK.B,META,UNH,JNJ,JPM,V,PG,XOM,HD,CVX,MA,BAC,ABBV,PFE,AVGO,COST,DIS,KO"
}
```

| Parameter               | Purpose                                                                    |
|---------------------------|-----------------------------------------------------------------------------|
| `DefaultStockSymbol`     | The ticker used as a fallback default                                       |
| `DefaultOrderQuantity`   | The share quantity pre-filled on the `Trade` page when first opened        |
| `Top25PopularStocks`     | The list of tickers shown on the Explore page unless `showAll=true` is passed |

The `Serilog` section controls the log level, the sinks (`Console`, `Seq`), and the Seq server address (`http://localhost:5341` by default).

---

## 🧭 Application Routes

| Route                             | Controller / Action                      | Description                                  |
|-----------------------------------|------------------------------------------|---------------------------------------------|
| `GET /`                           | `StocksController.Explore`               | Home page with the stock list                |
| `GET /Stocks/Explore/{stock?}`    | `StocksController.Explore`               | Stock list + detail card for the selected stock (`?showAll=true` shows all) |
| `GET /Trade/{stockSymbol?}`      | `TradeController.Index`                  | Trading page for a specific stock (defaults to `MSFT`) |
| `POST /Trade/BuyOrder`           | `TradeController.BuyOrder`               | Places a buy order                            |
| `POST /Trade/SellOrder`          | `TradeController.SellOrder`              | Places a sell order                           |
| `GET /Trade/Orders`              | `TradeController.Orders`                 | List of all buy/sell orders                   |
| `GET /Trade/OrdersPDF`           | `TradeController.OrdersPDF`              | Exports order history as a PDF (landscape)    |
| `GET /Error`                     | `HomeController.Error`                   | Error page (Production)                       |

---

## 🪵 Logging

The app uses **Serilog** for structured logging:

- All requests are logged via `UseSerilogRequestLogging()` and `AddHttpLogging()`.
- Logs are written to the **console** and optionally shipped to **Seq** (`http://localhost:5341` by default — change this in `appsettings.json` if your Seq instance runs elsewhere).
- In `FinnhubRepository`, every response from the Finnhub API is additionally attached to the log entries via `IDiagnosticContext` (`"Response from finnhub"`), which makes it easier to diagnose issues with the external API.
- Unhandled exceptions are caught by `ExceptionHandlingMiddleware` and logged with the exception's type and message (including the `InnerException`, if any) before being re-thrown (`throw;`), so that ASP.NET Core's standard handler (`UseExceptionHandler("/Error")`) can show the user the error page.

---

## 🧾 PDF Export

The **Orders** page includes a "Download as PDF" link that hits `GET /Trade/OrdersPDF`. The document is generated by the **Rotativa.AspNetCore** library, which renders the `OrdersPDF.cshtml` Razor view into a PDF via `wkhtmltopdf` with the following settings:

- Page orientation: **Landscape**
- Margins: 20 mm on all sides

The path to `wkhtmltopdf` is configured at application startup:

```csharp
Rotativa.AspNetCore.RotativaConfiguration.Setup("wwwroot", wkhtmltopdfRelativePath: "Rotativa");
```

---

## 🧪 Testing

Tests live in the `StockPriceAppTest` project and use **xUnit** + **Moq** + **AutoFixture**:

| File                                  | Test type                | What it covers                                                  |
|-----------------------------------------|---------------------------|------------------------------------------------------------------|
| `StocksServiceTest.cs`                  | Unit                       | `StocksService` business logic (creating/fetching orders) against a mocked repository |
| `StocksControllerTest.cs`               | Unit / controller          | `StocksController` logic (Explore)                                |
| `TradeControllerIntegrationTest.cs`     | Integration                 | The full HTTP pipeline via `WebApplicationFactory`                |
| `CustomWebApplicationFactory.cs`        | Test infrastructure         | Boots the app in the `Test` environment: replaces SQL Server with **EF Core InMemory** and mocks `IFinnhubRepository` so tests don't depend on the real Finnhub API |

Run all tests:

```bash
cd StockPriceAppSolution
dotnet test
```

> Because `Program.cs` explicitly checks `builder.Environment.IsEnvironment("Test")`, neither a real database nor `Rotativa` is wired up in the test environment — this is by design, to keep integration tests fast, isolated, and free of external dependencies.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file.

```
MIT License
Copyright (c) 2025 Vladislav Bezruchko
```

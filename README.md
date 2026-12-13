# Readit

A .NET 8.0 microservices-based online bookstore application designed for Microsoft Azure.

![Architecture Diagram](resources/readit_architecture_v2.png)

## Features

- **Catalog Service**: Browse books and manage inventory
- **Cart Service**: Add items to cart and checkout
- **Order Service**: Process orders using Azure Functions
- **Security**: Microsoft Entra ID for authentication
- **Deployment**: Docker containers and Kubernetes
- **Infrastructure**: ARM templates for Azure resources

## Project Structure

```text
├── readit_catalog/     # Book catalog & browsing (ASP.NET Core Razor Pages, EF Core/SQL, Redis)
├── readit_cart/        # Shopping cart & checkout (ASP.NET Core Razor Pages, Redis, Blob Storage, Docker/K8s)
├── readit_inventory/   # Stock management with Microsoft Entra ID auth (ASP.NET Core Razor Pages, EF Core/SQL)
├── readit_order/       # Order processing functions (Azure Functions v4: Cosmos DB & Blob Storage)
├── arm_templates/      # ARM template (template.json, parameters.json) for Azure VM & networking
├── docs/               # Architecture diagrams (readit_architecture.png, etc.), resources_list.xlsx, and CLI notes
└── README.md
```

## Tech Stack

- **Runtime & Frameworks:** .NET 8.0, ASP.NET Core Razor Pages, Azure Functions v4
- **Data & Caching:** Entity Framework Core (SQL Server / SQLite / InMemory), Redis (`ServiceStack.Redis`), Azure Cosmos DB, Azure Blob Storage
- **Auth & Deployment:** Microsoft Entra ID (OpenID Connect), Docker, Kubernetes, ARM Templates

## Getting Started

1. **Configure settings:** Update `appsettings.json` (in `readit_catalog`, `readit_cart`, `readit_inventory`) and `local.settings.json` (in `readit_order`) with your Azure SQL (`BooksDB`), Redis (`Redis:ConnectionString`), `OrderFunctionUrl`, `AzureAd`, Cosmos DB, and Storage connection values.
2. **Run the web services:**
   ```powershell
   dotnet run --project readit_catalog/catalog.csproj
   dotnet run --project readit_cart/cart.csproj
   dotnet run --project readit_inventory/inventory.csproj
   ```
3. **Run the order function app:**
   ```powershell
   cd readit_order
   func start
   ```

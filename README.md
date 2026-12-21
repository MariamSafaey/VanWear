# VanWear — buy and sell clothes online

An ASP.NET Core MVC web application for buying and selling clothing. Buyers browse and order, sellers list what they have, and admins manage users, items, stock and orders.

## What it does

- **Accounts and roles** — ASP.NET Identity with email confirmation, and three roles seeded at startup: `Admin`, `User` and `Manager`. Role checks guard the admin pages.
- **Listings** — sellers add, edit and delete clothing items with images, prices, descriptions and stock, filed under categories.
- **Browsing** — category, size, brand and price filters, search, and item pages with ratings.
- **Cart and orders** — a persistent cart per user, checkout, and an order history page; stock is decremented through a dedicated stock service rather than inside the controllers.
- **Admin area** — manage users, items, categories, stock and orders, and assign roles.
- **Email** — order and account mail sent through MailKit, with a Hangfire background job for the work that should not block a request.
- **Ratings** — users rate items, through a dedicated rating service.

## Stack

| Layer | What it uses |
| --- | --- |
| Framework | ASP.NET Core 8 MVC (`net8.0`) |
| Data | Entity Framework Core with SQL Server, migrations in `Shopping Cart 2/Migrations` |
| Auth | ASP.NET Identity (`ApplicationUser`, `IdentityRole`) |
| Background jobs | Hangfire |
| Email | MailKit |
| Frontend | Razor views, Bootstrap, plain JavaScript in `wwwroot` |

The solution file is `Shopping Cart 2.sln`; the web project is `Shopping Cart 2/Shopping Cart 2.csproj`.

## Run it locally

1. Install the .NET 8 SDK and a SQL Server instance (LocalDB is enough).
2. Set the connection string in `Shopping Cart 2/appsettings.json` under `ConnectionStrings:DefaultConnection`. The committed one points at a specific machine's SQL Server, so it will not work on another box as it stands.
3. Put the Gmail account and app password the mailer uses in user secrets rather than in `appsettings.json` — the project already has a `UserSecretsId` for this:

   ```bash
   cd "Shopping Cart 2"
   dotnet user-secrets set "Gmail:Email" "you@example.com"
   dotnet user-secrets set "Gmail:Password" "your-app-password"
   ```

4. Restore, create the database, and run:

   ```bash
   dotnet restore
   dotnet ef database update --project "Shopping Cart 2"
   dotnet run --project "Shopping Cart 2"
   ```

Startup seeds the three roles and calls `DbSeeder.SeedDefaultData`, which creates the first admin account.

## Current state

A coursework project, complete enough to run end to end. Two things to fix before it goes anywhere public: the connection string and the mail credentials are committed in `appsettings.json` instead of coming from user secrets or environment variables, and there is no payment integration — checkout records an order but takes no money.

# SmartInventoryPOS

## Overview
SmartInventoryPOS is a desktop Point of Sale (POS) and Inventory Management System built with C#, Windows Forms (WinForms), Entity Framework Core, and SQLite. It streamlines daily shop operations including product catalog management, supplier and purchase tracking, customer records, point-of-sale billing, invoice generation, sales history, and business reports.

## Tech Stack
- C# and Windows Forms (WinForms)
- Entity Framework Core (EF Core) and Migrations
- SQLite Database

## Modules
- Authentication & Main UI: LoginForm, Form1, AppTheme.cs
- Product & Stock Management: ProductsForm, PurchaseForm, SuppliersForm
- Sales & Billing: SalesForm, SalesHistoryForm, InvoiceForm, CustomersForm
- Reporting: ReportsForm
- Architecture & Database Layer: Core, Data, Models, Migrations, SmartInventoryPOS.csproj

## Getting Started
1. git clone https://github.com/Parvezpranto160-debug/SmartInventoryPOS-New.git
2. cd SmartInventoryPOS-New
3. dotnet restore
4. dotnet build
5. dotnet ef database update

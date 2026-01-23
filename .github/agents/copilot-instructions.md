# quote-generation-poc Development Guidelines

Auto-generated from all feature plans. Last updated: 2026-01-22

## Active Technologies
- C# .NET 8 + ASP.NET Core (Web API), Dynamics 365 SDK, Azure Durable Functions (workflow orchestration), QuestPDF or DinkToPDF (PDF generation), Pact.NET (contract testing) (001-agentic-quote-system)
- Azure SQL Database or PostgreSQL 15+ (transactional data + analytics), Azure Blob Storage (quote PDFs) (001-agentic-quote-system)
- C# .NET 8 + ASP.NET Core (Web API), Dynamics 365 SDK, Azure Durable Functions (workflow orchestration), QuestPDF or DinkToPDF (PDF generation), Pact.NET (contract testing), Polly (resilience) (001-agentic-quote-system)
- Azure SQL Database or PostgreSQL 15+ (transactional data + analytics), Azure Blob Storage (quote PDFs), Redis (caching) (001-agentic-quote-system)

- Python 3.11+ + FastAPI, simple-salesforce (Salesforce SDK), msal-python (Dynamics 365), Temporal.io (workflow engine), WeasyPrint (PDF generation), Pact (contract testing) (001-agentic-quote-system)

## Project Structure

```text
backend/
frontend/
tests/
```

## Commands

cd src; pytest; ruff check .

## Code Style

Python 3.11+: Follow standard conventions

## Recent Changes
- 001-agentic-quote-system: Added C# .NET 8 + ASP.NET Core (Web API), Dynamics 365 SDK, Azure Durable Functions (workflow orchestration), QuestPDF or DinkToPDF (PDF generation), Pact.NET (contract testing), Polly (resilience)
- 001-agentic-quote-system: Added C# .NET 8 + ASP.NET Core (Web API), Dynamics 365 SDK, Azure Durable Functions (workflow orchestration), QuestPDF or DinkToPDF (PDF generation), Pact.NET (contract testing)

- 001-agentic-quote-system: Added Python 3.11+ + FastAPI, simple-salesforce (Salesforce SDK), msal-python (Dynamics 365), Temporal.io (workflow engine), WeasyPrint (PDF generation), Pact (contract testing)

<!-- MANUAL ADDITIONS START -->
<!-- MANUAL ADDITIONS END -->

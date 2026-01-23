# Implementation Plan: Agentic Quote Generation System

**Branch**: `001-agentic-quote-system` | **Date**: January 22, 2026 | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `/specs/001-agentic-quote-system/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

An intelligent quote generation system that reduces construction company quote cycles from 14-21 days to same-day turnaround for standard deals. The system integrates with CRM, validates technical feasibility through product configuration engines, applies complex pricing rules with multi-tier discounts, routes approvals based on deal parameters, generates quotes with jurisdiction-specific legal terms, creates ERP sales orders with revenue recognition schedules, and learns win rate patterns to optimize future quotes.

## Technical Context

**Language/Version**: C# .NET 8  
**Application Framework**: .NET Aspire 8.0+ (cloud-native orchestration, observability, service defaults)  
**Primary Dependencies**: ASP.NET Core (Web API), Dynamics 365 SDK, Azure Durable Functions (workflow orchestration), QuestPDF or DinkToPDF (PDF generation), Pact.NET (contract testing), Polly (resilience)  
**Storage**: Azure SQL Database or PostgreSQL 15+ (transactional data + analytics), Azure Blob Storage (quote PDFs), Redis (caching)  
**Testing**: xUnit or NUnit (unit/integration), Pact.NET (contract testing), WireMock.Net (HTTP mocking for external APIs)  
**Target Platform**: Microsoft Azure (Azure Container Apps or AKS, Azure SQL/PostgreSQL, Blob Storage, Application Insights, Redis)  
**Project Type**: Web application (backend API + frontend portal for sales reps)  
**Performance Goals**: Quote generation <2 hours for standard deals, pricing calculation <5 seconds, API p95 <200ms  
**Constraints**: CRM/ERP API rate limits (mitigated by circuit breaker with Polly), SOC 2 compliance requirements, 100 concurrent users  
**Scale/Scope**: 50 sales representatives, 5000 quotes annually, 1000 customers, US + Canada jurisdictions, 5-tier volume discount structure

**Research Status**: ✓ Complete - See [research.md](research.md) for detailed technology decisions and rationale

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

**Note**: Constitution file is a template without specific principles defined. The following represents standard best practices that should be validated against actual project constitution when it is established:

### Architectural Principles
- ✓ **Library-First Design**: Core pricing logic, feasibility validation, and document generation should be isolated as testable libraries
- ✓ **Integration-First Testing**: Critical for CRM, ERP, and product configuration engine integrations - contract tests required
- ✓ **Observability**: Comprehensive logging for approval workflows, pricing calculations, and external system calls
- ⚠️ **Complexity Justified**: Multi-system integration (CRM + ERP + Configuration Engine) adds complexity - justified by business requirement to eliminate 14-21 day cycle time

### Constitution Status
The project constitution template is not yet populated with specific principles. This plan proceeds with industry-standard practices for enterprise integration systems. Once constitution is ratified, this section must be reviewed for compliance.

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
backend/
├── QuoteSystem.AppHost/          # .NET Aspire orchestration project
│   └── Program.cs                # Service configuration and orchestration
├── QuoteSystem.ServiceDefaults/  # Shared Aspire service defaults
│   └── Extensions.cs             # Observability, resilience, health checks
├── QuoteSystem.Api/              # Main API project
│   ├── Controllers/              # REST API endpoints
│   │   ├── QuotesController.cs
│   │   ├── ApprovalsController.cs
│   │   └── AnalyticsController.cs
│   ├── Models/                   # Entity models: Quote, Customer, ApprovalRequest, etc.
│   ├── Services/                 # Business logic
│   │   ├── Pricing/              # Pricing calculation engine, discount rules
│   │   ├── Feasibility/          # Product configuration validation
│   │   ├── Approval/             # Workflow routing and approval management
│   │   ├── Document/             # Quote document generation, legal clause selection
│   │   └── Analytics/            # Win rate analysis and learning
│   ├── Integrations/             # External system adapters
│   │   ├── Crm/                  # CRM adapter (Dynamics 365, Salesforce)
│   │   ├── Erp/                  # ERP adapter (SAP, Oracle)
│   │   └── Config/               # Product configuration engine adapter
│   ├── Data/                     # EF Core DbContext and repositories
│   └── Program.cs                # Application startup with Aspire defaults
├── QuoteSystem.Functions/        # Azure Durable Functions for workflows
│   ├── Orchestrators/            # Durable orchestrators
│   │   └── QuoteGenerationOrchestrator.cs
│   └── Activities/               # Durable activities
│       ├── ValidateFeasibilityActivity.cs
│       ├── CalculatePricingActivity.cs
│       └── CreateErpOrderActivity.cs
└── QuoteSystem.Tests/
    ├── Unit/                     # Service and model unit tests
    ├── Integration/              # End-to-end workflow tests
    └── Contract/                 # CRM/ERP/Config Engine contract tests (Pact.NET)

frontend/
├── src/
│   ├── components/               # Reusable UI components
│   │   ├── quote-form/           # Quote data entry
│   │   ├── approval-queue/       # Approval management UI
│   │   └── analytics-dashboard/  # Win rate visualizations
│   ├── pages/                    # Page components
│   │   ├── create-quote/         # Quote creation workflow
│   │   ├── quote-detail/         # Quote view/edit
│   │   ├── approvals/            # Approval dashboard
│   │   └── insights/             # Analytics and insights
│   └── services/                 # API clients, state management
└── tests/
    ├── e2e/                      # End-to-end UI tests
    └── unit/                     # Component unit tests
```

**Structure Decision**: Selected web application architecture with .NET Aspire orchestration. The AppHost project manages service configuration, dependencies, and orchestration for local development and cloud deployment. Backend API handles all external system integrations (CRM, ERP, configuration engine) and complex business rules. Durable Functions provide workflow orchestration. Frontend provides intuitive interface for quote creation, approval management, and analytics visualization.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

**No violations identified.** The multi-system integration approach aligns with standard enterprise architecture practices and is justified by the business requirement to eliminate 14-21 day quote cycles.
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |

# Quickstart Guide: Agentic Quote Generation System

**Date**: January 22, 2026  
**Feature**: Agentic Quote Generation System  
**For**: Development Team

## Overview

This guide provides a structured approach to implementing the agentic quote generation system based on the prioritized user stories. Each phase delivers independently valuable functionality that can be deployed and tested.

---

## Phase 1: Standard Quote Generation (P1 - Core MVP)

**Goal**: Reduce quote cycle time from 14-21 days to same-day for standard deals (~60-70% of volume)

**User Story**: [User Story 1 from spec.md](spec.md#user-story-1---standard-quote-generation-with-auto-approval-priority-p1)

### 1.1 Foundation Setup (Week 1)

**Infrastructure**:
- Set up Azure Container Apps or Azure Kubernetes Service
- Provision Azure Database for PostgreSQL or Azure SQL
- Configure Azure Blob Storage for quote PDFs
- Set up Azure Application Insights for monitoring
- Configure Azure Key Vault for secrets
- Provision Azure Cache for Redis

**Development Environment**:
- .NET 8 SDK and .NET Aspire workload (`dotnet workload install aspire`)
- Create Aspire AppHost project for orchestration
- SQL Server or PostgreSQL database schema (from [data-model.md](data-model.md))
- ASP.NET Core Web API project with Aspire service defaults
- xUnit/NUnit configuration with coverage reporting
- Aspire Dashboard for local development

**Deliverables**:
- [ ] Infrastructure provisioned and accessible
- [ ] .NET Aspire solution structure created (AppHost + API projects)
- [ ] Database schema deployed with migrations (EF Core)
- [ ] ASP.NET Core Web API with Aspire defaults running locally and in Azure
- [ ] Aspire Dashboard accessible for local development
- [ ] CI/CD pipeline configured (Azure DevOps or GitHub Actions) with Aspire deployment

### 1.2 CRM Integration (Week 2)

**Implementation**:
- CRM adapter interface (`ICRMAdapter`)
- Dynamics 365 SDK integration (Microsoft.PowerPlatform.Dataverse.Client)
- OAuth 2.0 authentication flow with MSAL.NET
- Circuit breaker pattern with Polly library
- Customer data synchronization

**Entities**: Customer, User (from [data-model.md](data-model.md))

**API Endpoints**:
- `GET /customers/{customer_id}` - Retrieve customer details

**Tests**:
- [ ] Pact contract tests for CRM API
- [ ] Unit tests for CRM adapter
- [ ] Integration tests with VCR.py recorded fixtures

**Acceptance Criteria**:
- ✓ System retrieves customer tier, jurisdiction, and requirements from CRM
- ✓ Circuit breaker triggers after 3 consecutive failures
- ✓ Customer data cached locally to reduce API calls

### 1.3 Quote Creation & Feasibility Validation (Week 3)

**Implementation**:
- Quote entity CRUD operations
- Product configuration engine adapter
- Feasibility validation workflow (Temporal.io)
- Quote state machine (draft → validating_feasibility → calculating_pricing)

**Entities**: Quote, QuoteLineItem

**API Endpoints**:
- `POST /quotes` - Create new quote
- `GET /quotes/{quote_id}` - Get quote details
- `PATCH /quotes/{quote_id}` - Update quote (draft only)
- `POST /quotes/{quote_id}/submit` - Submit for processing

**Tests**:
- [ ] Quote validation tests (required fields, constraints)
- [ ] Feasibility workflow tests (success and failure paths)
- [ ] State machine transition tests

**Acceptance Criteria**:
- ✓ Sales rep can input customer requirements and deal size
- ✓ System validates technical feasibility via product configuration engine within 5 minutes
- ✓ Feasibility results stored in quote record

### 1.4 Pricing Calculation Engine (Week 4)

**Implementation**:
- Pricing rule engine service
- Volume discount calculation (5-tier structure from FR-009)
- Customer tier-based pricing
- Margin threshold enforcement
- Auto-approval logic

**Entities**: PricingRule

**Pricing Rules to Implement**:
- Customer tier factors (Standard/Premium/Enterprise)
- Volume discounts: <$500K=0%, $500K-$1M=5%, $1M-$2M=10%, $2M-$5M=15%, >$5M=20%
- Margin floor: 15% minimum

**Tests**:
- [ ] Pricing calculation unit tests (various deal sizes and tiers)
- [ ] Volume discount tier tests
- [ ] Margin threshold tests
- [ ] Auto-approval criteria tests

**Acceptance Criteria**:
- ✓ System calculates base price, discounts, and final quote amount
- ✓ Margin percentage calculated and validated against 15% threshold
- ✓ Quotes meeting auto-approval criteria (<$1M, ≤20% discount, ≥20% margin) marked as approved

### 1.5 Quote Document Generation (Week 5)

**Implementation**:
- Legal clause selection logic (jurisdiction-based)
- Razor or Scriban quote templates
- QuestPDF or DinkToPDF for PDF generation
- Azure Blob Storage integration
- Quote document workflow (approved → generated → sent)

**Entities**: LegalClause, QuoteLegalClause

**Tests**:
- [ ] Legal clause selection tests (by jurisdiction and contract value)
- [ ] PDF generation tests (template rendering)
- [ ] Document storage tests

**Acceptance Criteria**:
- ✓ System selects appropriate legal clauses for customer jurisdiction
- ✓ PDF quote generated with customer details, pricing, and legal terms
- ✓ Sales rep can download quote within same business day

### 1.6 End-to-End Testing & Deployment (Week 6)

**Implementation**:
- E2E smoke tests for full quote flow
- Performance testing (2-hour SLA for standard deals)
- Production deployment
- Monitoring dashboards (Application Insights)

**Tests**:
- [ ] E2E test: Create quote → Validate feasibility → Calculate pricing → Auto-approve → Generate PDF
- [ ] Performance test: 100 concurrent quote creations
- [ ] Load test: 1000 quotes in 24 hours

**Acceptance Criteria**:
- ✓ Complete standard quote flow executes in <2 hours
- ✓ System handles 100 concurrent users without degradation
- ✓ Monitoring alerts configured for failures and SLA violations

---

## Phase 2: Approval Workflows (P2 - High-Value Deals)

**Goal**: Enable complex deals with intelligent approval routing (~20-30% of volume)

**User Story**: [User Story 2 from spec.md](spec.md#user-story-2---complex-quote-with-multi-level-approval-routing-priority-p2)

### 2.1 Approval Routing Engine (Week 7)

**Implementation**:
- Approval requirement detection logic
- Approval routing rules (FR-020 thresholds)
- Azure Durable Functions orchestration
- Notification system (email alerts via SendGrid or Azure Communication Services)

**Entities**: ApprovalRequest

**Routing Thresholds** (from FR-020):
- Finance: discount >25% OR margin <15%
- Legal: material contract changes
- Executive: deal size >$3M OR discount >30%

**API Endpoints**:
- `GET /approvals` - List approval requests (with filters)
- `POST /approvals/{approval_id}/approve` - Approve quote
- `POST /approvals/{approval_id}/reject` - Reject quote
- `POST /approvals/{approval_id}/request-changes` - Request modifications

**Tests**:
- [ ] Approval routing tests (various deal parameters)
- [ ] Multi-level approval tests (finance + executive)
- [ ] Timeout and escalation tests

**Acceptance Criteria**:
- ✓ System identifies approval requirements based on deal parameters
- ✓ Approval requests routed to appropriate stakeholders with deal context
- ✓ Approvers receive email notifications with quote details

### 2.2 Approval Dashboard (Week 8)

**Implementation**:
- Frontend approval queue UI
- Quote detail view with approval context
- Approve/reject/request-changes actions
- Real-time status updates

**Tests**:
- [ ] UI component tests
- [ ] E2E approval workflow tests

**Acceptance Criteria**:
- ✓ Approvers can view pending requests in dashboard
- ✓ Approvers can approve, reject, or request changes with comments
- ✓ Sales reps see approval status and approver comments in real-time

### 2.3 Modification and Re-Approval (Week 9)

**Implementation**:
- Quote modification workflow for requested changes
- Re-routing logic after modifications
- Approval audit trail

**Tests**:
- [ ] Modification workflow tests
- [ ] Re-approval routing tests
- [ ] Audit trail tests

**Acceptance Criteria**:
- ✓ Sales rep can modify quote based on approver feedback
- ✓ Modified quote re-routes for approval if still required
- ✓ All approval history visible in audit trail

---

## Phase 3: ERP Integration (P3 - Quote-to-Cash)

**Goal**: Automate sales order creation in ERP system

**User Story**: [User Story 3 from spec.md](spec.md#user-story-3---erp-integration-and-sales-order-creation-priority-p3)

### 3.1 ERP Adapter & Order Creation (Week 10)

**Implementation**:
- ERP adapter interface (`IERPAdapter`)
- SAP or Oracle API integration
- Azure Functions or Hangfire for async job queue
- Idempotency handling
- Quote-to-order data mapping

**Entities**: SalesOrder, RevenueScheduleEntry

**API Endpoints**:
- `POST /quotes/{quote_id}/accept` - Mark quote accepted, trigger ERP sync

**Tests**:
- [ ] Pact contract tests for ERP API
- [ ] Order creation tests (success and failure)
- [ ] Idempotency tests (retry doesn't create duplicates)
- [ ] Data mapping tests

**Acceptance Criteria**:
- ✓ Accepted quote creates sales order in ERP with correct line items and pricing
- ✓ Revenue recognition schedule created based on contract terms
- ✓ Sales rep sees ERP order confirmation with order number

### 3.2 Error Handling & Retry (Week 11)

**Implementation**:
- ERP failure detection and logging
- Retry queue with exponential backoff
- Manual retry capability for ops team
- Error alert notifications

**Tests**:
- [ ] Failure handling tests
- [ ] Retry logic tests
- [ ] Alert notification tests

**Acceptance Criteria**:
- ✓ Failed ERP syncs logged with error details
- ✓ System automatically retries failed orders
- ✓ Ops team can manually trigger retry from admin UI

---

## Phase 4: Analytics & Learning (P4 - Optimization)

**Goal**: Provide insights to optimize pricing and response strategies

**User Story**: [User Story 4 from spec.md](spec.md#user-story-4---win-rate-analysis-and-learning-priority-p4)

### 4.1 Win Rate Tracking (Week 12)

**Implementation**:
- Win/loss outcome capture
- WinRateMetric data collection
- TimescaleDB setup for time-series data

**Entities**: WinRateMetric

**API Endpoints**:
- `PATCH /quotes/{quote_id}` - Update with win/loss status

**Tests**:
- [ ] Outcome tracking tests
- [ ] Data aggregation tests

**Acceptance Criteria**:
- ✓ System tracks quote outcomes (won/lost/abandoned)
- ✓ Deal parameters captured for analysis

### 4.2 Win Rate Analysis (Week 13)

**Implementation**:
- Statistical analysis engine (ML.NET or Math.NET)
- Correlation analysis (discount vs win rate, response time vs win rate)
- Segmentation by deal size, customer tier, competitive situation

**API Endpoints**:
- `GET /analytics/win-rates` - Win rate analysis with segmentation
- `GET /analytics/recommendations/{quote_id}` - AI recommendations

**Tests**:
- [ ] Analysis algorithm tests
- [ ] Recommendation generation tests

**Acceptance Criteria**:
- ✓ System shows win rate correlations by discount level and response time
- ✓ Analysis identifies optimal discount ranges for different deal types
- ✓ Competitive intelligence shows win rate differences by competitor

### 4.3 Predictive Recommendations (Week 14)

**Implementation**:
- ML model training on historical data
- Recommendation engine for new quotes
- A/B testing framework for recommendation effectiveness

**Tests**:
- [ ] Model accuracy tests
- [ ] Recommendation relevance tests

**Acceptance Criteria**:
- ✓ System suggests optimal discount ranges for new quotes
- ✓ Response time targets provided based on similar won deals
- ✓ Recommendations improve win rates by 15% within 6 months (SC-009 from spec.md)

---

## Technology Stack Summary

(From [research.md](research.md))

**Backend**:
- C# .NET 8
- .NET Aspire 8.0+ (cloud-native orchestration, observability)
- ASP.NET Core Web API (async REST API)
- Azure Durable Functions (workflow orchestration)
- Hangfire or Azure Functions (background jobs)
- Entity Framework Core (ORM)
- EF Core Migrations (database migrations)
- Polly (resilience patterns)

**Frontend**:
- React or Blazor (to be determined)
- TypeScript (React) or C# (Blazor)
- REST API client

**Database**:
- Azure SQL Database or PostgreSQL 15+
- Azure Database for SQL/PostgreSQL

**Document Generation**:
- Razor templates or Scriban
- QuestPDF or DinkToPDF (PDF generation)

**Testing**:
- xUnit or NUnit (unit/integration)
- Pact.NET (contract testing)
- WireMock.Net (HTTP mocking)

**Infrastructure**:
- Microsoft Azure (Container Apps/AKS, SQL/PostgreSQL, Blob Storage, Application Insights, Key Vault, Redis)
- .NET Aspire (service orchestration, observability, deployment)
- Docker + Kubernetes (if using AKS) or Azure Container Apps
- Azure DevOps or GitHub Actions (CI/CD) with Aspire integration

---

## Development Principles

**Test-Driven Development**:
- Write tests first for all business logic
- Unit test coverage target: 80%+
- Integration tests for all external system interactions
- Contract tests for CRM/ERP APIs

**Iterative Deployment**:
- Each phase deliverable is independently deployable
- Feature flags for gradual rollout
- Monitoring and rollback plan for each deployment

**Observability**:
- Structured logging (JSON format)
- Distributed tracing for workflows
- Performance metrics (quote generation time, API response time)
- Business metrics (quote volume, win rates, approval times)

**Code Review**:
- All code reviewed by at least one other developer
- Constitution compliance check (once constitution is ratified)
- Security review for authentication and authorization changes

---

## Success Metrics

(From [spec.md Success Criteria](spec.md#success-criteria-mandatory))

**Phase 1 Targets**:
- Quote cycle time <1 business day for standard deals (SC-001)
- 90%+ auto-approval rate for standard deals (SC-003)
- Sales rep interaction time <30 minutes per quote (SC-004)

**Phase 2 Targets**:
- Quote cycle time <5 business days for complex deals (SC-002)
- 80% reduction in approval coordination overhead (SC-005)

**Phase 3 Targets**:
- 99%+ ERP order creation accuracy (SC-006)

**Phase 4 Targets**:
- 15% win rate improvement within 6 months (SC-009)
- 60% reduction in competitive losses due to slow response (SC-010)

---

## Risk Mitigation

**CRM/ERP Availability**:
- Circuit breakers prevent cascading failures
- Retry queues handle transient errors
- Manual fallback procedures documented

**Performance**:
- Load testing before production deployment
- Horizontal scaling capability (Kubernetes)
- Database read replicas for analytics queries

**Data Quality**:
- Input validation at API boundary
- Database constraints prevent invalid data
- Data reconciliation scripts for CRM/ERP sync

**Security**:
- Azure AD authentication required
- Role-based access control (RBAC)
- Secrets stored in Azure Key Vault
- Audit logging for all quote and approval actions

---

## Next Steps

1. **Review & Approval**: Stakeholder review of this quickstart plan
2. **Team Onboarding**: Development team familiarization with architecture and tech stack
3. **Sprint Planning**: Break Phase 1 tasks into 2-week sprints
4. **Infrastructure Setup**: Provision Azure resources and development environments
5. **Begin Phase 1.1**: Foundation setup and database schema deployment

For implementation details, see:
- [spec.md](spec.md) - Feature specification
- [plan.md](plan.md) - Implementation plan
- [data-model.md](data-model.md) - Data entities and relationships
- [research.md](research.md) - Technology decisions and rationale
- [contracts/api-spec.yaml](contracts/api-spec.yaml) - OpenAPI specification

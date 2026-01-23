# Technology Stack Research: Agentic Quote Generation System

**Date**: January 22, 2026  
**Feature**: Agentic Quote Generation System  
**Spec**: [spec.md](spec.md) | **Plan**: [plan.md](plan.md)

## Executive Summary

This document provides technology stack recommendations for an enterprise agentic quote generation system serving construction companies. The system requires robust CRM/ERP integration, complex business logic processing, document generation, approval workflows, and analytics capabilities.

**Key Recommendations**:
- **Backend Language**: Python 3.11+
- **CRM Integration**: Official SDKs (Salesforce SDK, Microsoft Dynamics SDK)
- **ERP Integration**: REST APIs with middleware layer
- **Database**: PostgreSQL (transactional) + PostgreSQL with TimescaleDB (analytics)
- **Document Generation**: WeasyPrint with Jinja2
- **Workflow Engine**: Temporal.io
- **Cloud Platform**: Microsoft Azure
- **Testing Strategy**: Pact for contract testing

---

## 1. Backend Language Choice

### Decision: **C# .NET 8**

### Rationale

1. **First-Class Microsoft Integration**: Native ecosystem for Azure and Dynamics 365:
   - **Dynamics 365**: Official C# SDK with complete feature coverage, best-in-class support
   - **Azure Services**: Native .NET SDKs for all Azure services with excellent tooling
   - **Enterprise Patterns**: Built-in support for enterprise integration patterns, SOLID principles
   - **Durable Functions**: Azure's native workflow orchestration (alternative to Temporal.io)

2. **Type Safety for Financial Operations**: Critical for pricing calculations and business logic:
   - Strong typing prevents pricing calculation errors at compile time
   - Decimal type native support for financial calculations (no floating-point errors)
   - Nullable reference types prevent null-reference exceptions
   - Pattern matching for complex business rules

3. **Performance and Concurrency**: 
   - No Global Interpreter Lock (GIL) - true multi-threading
   - Better performance for CPU-intensive pricing calculations
   - Async/await pattern for high-concurrency API operations
   - Entity Framework Core for efficient database operations with LINQ

4. **Construction Industry Alignment**:
   - Most construction companies have existing .NET development teams
   - Common in enterprise B2B software for manufacturing and construction
   - Familiar technology stack reduces hiring and training costs

### Alternatives Considered

**Python 3.11+**: 
- **Pros**: Superior ML/analytics libraries (pandas, scikit-learn), faster prototyping, simpler syntax
- **Cons**: Secondary Dynamics 365 SDK support, GIL limits true parallelism, weaker type safety for financial calculations
- **Why Rejected**: While Python excels at ML/analytics, C#'s native Azure/Dynamics integration and type safety for pricing calculations are more critical for this use case. Win rate analytics (P4) can use ML.NET or call Python microservices if needed.

**Java/Spring Boot**:
- **Pros**: Strongest enterprise credentials, excellent SAP/Oracle integration, superior type safety, best for large teams
- **Cons**: Slower development velocity, heavier runtime footprint, steeper learning curve, limited ML ecosystem
- **Why Rejected**: C# provides similar enterprise benefits with better Microsoft ecosystem integration and modern language features (async/await, LINQ, nullable types).

### Trade-offs

- **ML/Analytics Capabilities**: ML.NET is less mature than Python's scikit-learn; mitigated by keeping analytics simple (correlation analysis) or using Python microservice for complex ML
- **Multi-Platform**: .NET is cross-platform but still best on Windows/Azure; not an issue given Azure deployment
- **Ecosystem Size**: Smaller package ecosystem than Python/Node; mitigated by strong Microsoft and enterprise library support
- **Learning Curve**: Requires understanding of C# async patterns, dependency injection, EF Core

**Mitigation Strategies**:
- Use Polly for resilience patterns (circuit breakers, retries)
- Implement decimal type for all financial calculations (native precision)
- Use Azure Durable Functions for workflow orchestration (serverless, durable)
- Leverage Entity Framework Core with LINQ for clean data access
- Deploy as containers or Azure App Service for flexibility

---

## 2. Application Framework: .NET Aspire

### Decision: **.NET Aspire 8.0+**

### Rationale

1. **Cloud-Native Orchestration**:
   - Service discovery and orchestration for distributed components (API, background workers, Durable Functions)
   - Built-in support for Azure services (SQL, Blob Storage, Service Bus, Redis)
   - Simplified configuration management across environments
   - Developer dashboard for local development and debugging

2. **Observability by Default**:
   - Automatic OpenTelemetry integration (distributed tracing, metrics, logs)
   - Unified telemetry across all services flows to Application Insights
   - Health checks and readiness probes configured automatically
   - Structured logging with correlation IDs out of the box

3. **Resilience and Service Defaults**:
   - Built-in resilience patterns (timeouts, retries, circuit breakers via Polly)
   - Service-to-service communication with proper error handling
   - Standardized HTTP client configuration with telemetry
   - Connection pooling and resource management

4. **Azure Integration**:
   - Native Azure SDK integrations for SQL, Blob Storage, Key Vault
   - Azure Durable Functions orchestration support
   - Azure Service Bus for event-driven workflows
   - Seamless deployment to Azure Container Apps

### Implementation Benefits for Quote System

- **Quote API Service**: ASP.NET Core API with Aspire service defaults (telemetry, health checks, resilience)
- **Workflow Service**: Durable Functions for approval orchestration with Aspire observability
- **Background Jobs**: Hangfire or Azure Functions for ERP sync with distributed tracing
- **Database**: Azure SQL or PostgreSQL with automatic connection pooling and health checks
- **Storage**: Azure Blob Storage for PDFs with built-in resilience
- **Caching**: Redis for customer data caching with automatic failover

### Alternatives Considered

**Manual Service Configuration**:
- **Pros**: Full control over each service configuration
- **Cons**: Repetitive boilerplate, inconsistent observability, manual service discovery
- **Why Rejected**: Aspire eliminates boilerplate while maintaining flexibility. Standardized approach improves maintainability.

**Dapr (Distributed Application Runtime)**:
- **Pros**: Cloud-agnostic, pluggable components, multi-language support
- **Cons**: Additional complexity, sidecar architecture, less .NET-native
- **Why Rejected**: For a .NET-only application on Azure, Aspire provides better integration and simpler architecture.

### Trade-offs

- **Preview Status**: Aspire is relatively new (released 2024); mitigate by using stable release versions
- **.NET Ecosystem Lock-in**: Aspire is .NET-specific; not an issue given C# technology choice
- **Learning Curve**: Team needs to understand Aspire patterns; mitigate with Microsoft documentation and samples

**Implementation Checklist**:
- [ ] Create Aspire AppHost project for orchestration
- [ ] Add Aspire service defaults to API project
- [ ] Configure Azure SQL/PostgreSQL with Aspire component
- [ ] Add Azure Blob Storage with Aspire component
- [ ] Configure Redis cache with Aspire
- [ ] Set up Application Insights integration
- [ ] Test with Aspire developer dashboard

---

## 3. CRM Integration

### Decision: **Official SDKs with Adapter Pattern**

### Rationale

1. **Microsoft Dynamics 365 Integration** (Primary Focus):
   - **Recommended Library**: Official Dynamics 365 SDK for .NET (Microsoft.PowerPlatform.Dataverse.Client)
   - **Authentication**: Azure AD OAuth 2.0 (client credentials flow) using MSAL.NET
   - **Key APIs**:
     - Dataverse Web API for CRUD operations on Opportunity, Account entities
     - OData queries for filtering and relationships
     - Organization Service for complex operations and plugins
   - **Rate Limits**: 6,000 requests per user per 5 minutes; implement exponential backoff with Polly
   - **Advantages**: First-class .NET support, native Azure AD integration, comprehensive SDK documentation

2. **Salesforce Integration** (If Required):
   - **Recommended Library**: Salesforce .NET SDK or REST API via HttpClient
   - **Authentication**: OAuth 2.0 JWT Bearer Flow (server-to-server)
   - **Key APIs**: 
     - SOQL queries for Opportunity, Account, Contact objects
     - Composite API for batch operations (reduce API calls)
   - **Rate Limits**: 5,000-100,000 API calls/day depending on edition

3. **Best Practices**:
   - **Adapter Pattern**: Create unified interface (`ICRMAdapter`) with implementations for each CRM
   - **Caching Strategy**: Use IMemoryCache or Redis for customer/account data (15-30 min TTL)
   - **Webhook Integration**: Use Dataverse webhooks for real-time quote triggers instead of polling
   - **Error Handling**: Implement circuit breaker pattern with Polly library
   - **Audit Trail**: Log all CRM operations using ILogger with correlation IDs

### Alternatives Considered

**Zapier/Mulesoft Integration Platforms**:
- **Pros**: No-code/low-code, handles auth complexity, pre-built connectors
- **Cons**: Limited customization, adds external dependency, potential latency, cost per task/message
- **Why Rejected**: Pricing logic complexity requires fine-grained control; integration platforms add abstraction layer that complicates debugging. Better for simple workflows, not complex quote orchestration.

**Custom REST API Polling**:
- **Pros**: Complete control, no SDK dependencies
- **Cons**: Reinventing authentication, pagination, rate limiting; maintenance burden as APIs evolve
- **Why Rejected**: Official SDKs handle API version changes, rate limiting, and best practices; building from scratch increases technical debt.

### Trade-offs

- **Multi-CRM Support Complexity**: Supporting multiple CRMs increases testing surface area; mitigate with contract tests and clear abstraction boundaries
- **SDK Version Drift**: CRM vendors may deprecate SDK versions; mitigate with automated dependency updates and quarterly SDK review
- **Rate Limiting**: CRM APIs have strict limits; design for batch operations and implement request queuing
- **Authentication Management**: OAuth token refresh adds complexity; use robust libraries (authlib) and implement token caching

**Implementation Checklist**:
- [ ] Create `ICRMAdapter` interface
- [ ] Implement `DynamicsAdapter` with Microsoft.PowerPlatform.Dataverse.Client
- [ ] Implement `SalesforceAdapter` if multi-CRM support needed
- [ ] Build token refresh middleware with MSAL.NET
- [ ] Implement circuit breaker using Polly
- [ ] Add comprehensive logging with correlation IDs (ILogger)
- [ ] Write contract tests for each adapter using Pact.NET

---

## 3. ERP Integration

### Decision: **REST API Integration with Middleware Layer**

### Rationale

1. **SAP Integration**:
   - **Recommended Approach**: SAP OData APIs (SAP Gateway) or SAP Cloud Platform APIs
   - **Authentication**: OAuth 2.0 or SAP Basic Authentication over HTTPS
   - **Key Operations**:
     - Create Sales Order (SD module): POST to `/sap/opu/odata/sap/API_SALES_ORDER_SRV`
     - Revenue Recognition: Use SAP RAR (Revenue Accounting and Reporting)
     - Customer Master Data: Query Business Partner API
   - **Fallback**: PyRFC library for direct RFC calls when OData unavailable (requires SAP NetWeaver RFC SDK)
   - **Challenges**: SAP's complex data model, requires understanding of SD module structure

2. **Oracle EBS/Cloud Integration**:
   - **Recommended Approach**: Oracle REST APIs (Oracle Integration Cloud or direct EBS REST services)
   - **Authentication**: Oracle Cloud Infrastructure (OCI) Signature Auth or OAuth 2.0
   - **Key Operations**:
     - Create Sales Order: POST to Oracle Order Management REST endpoint
     - Revenue Management: Oracle Revenue Management Cloud API
     - Customer queries: Oracle Customer Hub API
   - **Alternative**: Direct database integration via cx_Oracle (not recommended; breaks encapsulation)

3. **Best Practices**:
   - **Middleware Layer**: Build `ERPAdapter` abstraction layer (similar to CRM pattern)
   - **Data Transformation**: Map quote data model to ERP-specific schemas using Pydantic models
   - **Idempotency**: Implement idempotency keys to prevent duplicate order creation on retry
   - **Async Processing**: Use Celery for ERP order creation (can take 30-60 seconds)
   - **Error Recovery**: Implement retry logic with exponential backoff; dead-letter queue for manual review
   - **Reconciliation**: Daily reconciliation job to verify quote→order mapping

### Alternatives Considered

**Direct Database Integration (cx_Oracle, pymssql)**:
- **Pros**: Faster than API calls, direct access to all data
- **Cons**: Bypasses ERP business logic, breaks encapsulation, violates vendor support agreements, schema changes break integration
- **Why Rejected**: ERPs have complex business rules (pricing, inventory allocation, credit checks) that must execute through proper channels. Direct DB access circumvents these critical validations.

**Enterprise Service Bus (ESB) - IBM MQ, Apache Camel**:
- **Pros**: Proven enterprise pattern, handles message transformation, supports multiple protocols
- **Cons**: Adds infrastructure complexity, requires separate ESB team/expertise, overkill for point-to-point integration
- **Why Rejected**: Modern REST APIs provide sufficient integration capabilities without heavy ESB infrastructure. ESB justified for >10 systems integration; this project has 2-3 systems.

**File-Based Integration (CSV/XML drops)**:
- **Pros**: Simple, no API complexity, batch-friendly
- **Cons**: No real-time feedback, requires scheduled batch jobs, error handling is manual, high latency
- **Why Rejected**: System requirements specify same-day quote turnaround and real-time order creation; file-based integration introduces unacceptable delays.

### Trade-offs

- **ERP Downtime Impact**: If ERP is down, order creation fails; mitigate with retry queue and fallback to manual order entry notification
- **Complex Data Mapping**: ERP data structures are complex (multi-level BOMs, pricing conditions); requires deep ERP domain knowledge
- **Version Management**: ERP upgrades may break API contracts; implement contract tests and version pinning
- **Transaction Consistency**: Quote acceptance and ERP order creation not in single transaction; use saga pattern for distributed transaction management

**Implementation Checklist**:
- [ ] Create `ERPAdapter` abstract base class
- [ ] Implement `SAPAdapter` using OData APIs
- [ ] Implement `OracleAdapter` using REST APIs
- [ ] Build idempotency middleware with Redis
- [ ] Implement Celery task for async order creation
- [ ] Add retry logic with exponential backoff (3 retries, max 5 min delay)
- [ ] Build reconciliation job (compare quotes vs ERP orders)
- [ ] Write contract tests for ERP adapters

---

## 4. Database Choice

### Decision: **PostgreSQL 15+ (Transactional + Analytics)**

### Rationale

1. **Transactional Database (Quotes, Approvals, Customers)**:
   - **PostgreSQL 15+** for all operational data
   - **Key Features**:
     - ACID compliance for quote/approval workflows (critical for financial accuracy)
     - JSONB support for flexible product configuration storage (complex nested structures)
     - Row-level security for multi-tenant data isolation
     - Full-text search for quote/customer search
     - Excellent Python ecosystem (psycopg3, SQLAlchemy 2.0)
   - **Schema Design**:
     - `quotes` table (id, customer_id, status, pricing_snapshot JSONB, created_at)
     - `approval_requests` table (id, quote_id, approver_id, status, comments)
     - `customers` table (id, crm_id, tier, metadata JSONB)
     - `pricing_rules` table (id, rule_definition JSONB, effective_date)

2. **Analytics Database (Win Rates, Time-Series)**:
   - **PostgreSQL + TimescaleDB Extension** for time-series analytics
   - **Alternative**: Separate PostgreSQL instance with partitioning
   - **Key Features**:
     - Hypertables for time-series quote metrics
     - Continuous aggregates for pre-computed win rate stats
     - Native SQL for analytics queries (no need to learn separate query language)
   - **Schema Design**:
     - `quote_events` hypertable (timestamp, quote_id, event_type, metadata JSONB)
     - Materialized views for aggregated win rates by customer tier, product, discount range

3. **Why Not SQL Server**:
   - SQL Server is excellent but adds licensing costs ($3,600/core perpetual or $200/month cloud)
   - PostgreSQL is open-source with zero licensing cost
   - PostgreSQL has superior JSONB performance for flexible schema
   - Only choose SQL Server if already standardized on Microsoft stack or require advanced features (e.g., SQL Server Integration Services)

### Alternatives Considered

**MongoDB (Document Database)**:
- **Pros**: Flexible schema, excellent for JSONB-heavy data, horizontally scalable
- **Cons**: Weaker transaction guarantees (until v4.2), no foreign key constraints, eventual consistency complexity
- **Why Rejected**: Financial data (quotes, pricing, approvals) requires strong ACID guarantees. PostgreSQL's JSONB provides schema flexibility without sacrificing transaction safety. Multi-document transactions in MongoDB are more complex than PostgreSQL.

**MySQL/MariaDB**:
- **Pros**: Widely known, good performance, mature ecosystem
- **Cons**: Weaker JSON support (JSON type less powerful than JSONB), less sophisticated query optimizer, limited window functions (older versions)
- **Why Rejected**: PostgreSQL's JSONB (binary JSON with indexing) significantly outperforms MySQL's JSON text type for complex product configuration queries. Window functions (ROW_NUMBER, RANK) are essential for win rate analytics.

**Separate Data Warehouse (Snowflake, Redshift, BigQuery)**:
- **Pros**: Optimized for analytics, handles massive scale, BI tool integration
- **Cons**: Adds infrastructure complexity, cost for small-medium data volumes, data replication lag
- **Why Rejected**: Quote volume likely <100k/year initially; PostgreSQL can handle analytics workload. Consider data warehouse when quote volume exceeds 1M/year or analytics queries impact transactional performance.

### Trade-offs

- **Scaling Limitations**: Single PostgreSQL instance limits to ~100k quotes/day; mitigate with read replicas and partitioning
- **Analytics Performance**: Complex aggregations may slow down transactional database; mitigate with TimescaleDB continuous aggregates or separate analytics replica
- **Backup Window**: Large databases increase backup time; use continuous archiving (WAL) and point-in-time recovery
- **Schema Evolution**: PostgreSQL schema changes require migration scripts; use Alembic for version-controlled migrations

**Implementation Checklist**:
- [ ] Set up PostgreSQL 15+ with TimescaleDB extension
- [ ] Define schema with proper indexes (customer_id, quote_status, created_at)
- [ ] Configure connection pooling (PgBouncer)
- [ ] Set up automated backups with 30-day retention
- [ ] Create read replica for analytics queries
- [ ] Implement Alembic for schema migrations
- [ ] Set up monitoring (pg_stat_statements, query performance)

---

## 5. Document Generation

### Decision: **WeasyPrint + Jinja2 Templates**

### Rationale

1. **WeasyPrint for PDF Generation**:
   - **Strengths**: 
     - Renders HTML/CSS to PDF (leverage standard web technologies)
     - Excellent CSS Paged Media support (page breaks, headers, footers, page numbers)
     - Handles complex layouts with tables, multi-column text, embedded images
     - Open-source (BSD license), no licensing costs
     - Python-native library (seamless integration)
   - **Use Case**: Generate quotes with multi-page layouts, legal clauses, pricing tables, company branding

2. **Jinja2 for Template Engine**:
   - **Strengths**:
     - Dynamic content insertion (customer name, pricing, dates)
     - Conditional rendering (show/hide clauses based on jurisdiction)
     - Loops for line items and pricing breakdowns
     - Template inheritance (base layout with regional variations)
   - **Template Structure**:
     ```
     templates/
     ├── base_quote.html         # Base layout (header, footer, styles)
     ├── standard_quote.html     # Standard terms
     ├── premium_quote.html      # Premium customer layout
     └── clauses/
         ├── california.html     # CA-specific construction terms
         ├── texas.html          # TX-specific clauses
         └── default.html        # Generic terms
     ```

3. **Legal Clause Management**:
   - Store clauses in database (id, jurisdiction, clause_type, html_content, effective_date)
   - Select clauses based on: customer jurisdiction, contract value, contract type
   - Version control for clause updates (track which quote used which clause version)

### Alternatives Considered

**ReportLab**:
- **Pros**: Python-native, programmatic PDF creation, pixel-perfect control
- **Cons**: Imperative API (complex code for layouts), harder to maintain templates, steep learning curve
- **Why Rejected**: WeasyPrint's declarative HTML/CSS approach is more maintainable. Non-technical stakeholders (legal, marketing) can review HTML templates; ReportLab requires Python expertise.

**LaTeX (e.g., pylatex)**:
- **Pros**: Publication-quality typography, excellent for academic/scientific documents
- **Cons**: Steep learning curve, LaTeX syntax unfamiliar to most teams, limited dynamic styling
- **Why Rejected**: Overkill for business documents. HTML/CSS skills are more common than LaTeX expertise.

**Headless Chrome (Puppeteer/Playwright)**:
- **Pros**: Pixel-perfect rendering (uses real browser), modern CSS support
- **Cons**: Requires Chrome/Chromium binary (large deployment footprint), slower than native libraries, Node.js dependency
- **Why Rejected**: WeasyPrint is lighter weight and sufficient for business document layouts. Only consider headless Chrome if advanced CSS features (CSS Grid, modern animations) are required.

**Commercial Tools (DocRaptor, PDFShift)**:
- **Pros**: Managed service, no infrastructure, guaranteed rendering quality
- **Cons**: Cost per document ($0.01-0.10/page), external dependency, data leaves your infrastructure
- **Why Rejected**: For business-critical quote generation, keeping PDF generation in-house eliminates external dependencies and ensures compliance (quotes may contain confidential pricing).

### Trade-offs

- **CSS Limitations**: WeasyPrint doesn't support all CSS3 features (no CSS Grid, limited flexbox); design templates with supported features
- **Font Licensing**: Custom fonts require proper licensing for PDF embedding; use system fonts or open-source fonts (Open Sans, Roboto)
- **Rendering Speed**: Complex multi-page PDFs may take 2-5 seconds; acceptable for quote generation but not real-time use
- **Testing**: Visual regression testing for PDFs is challenging; use snapshot testing and manual QA

**Implementation Checklist**:
- [ ] Install WeasyPrint and dependencies (Pango, GDK-PixBuf on Linux)
- [ ] Create base Jinja2 template with company branding
- [ ] Build clause selection logic (jurisdiction → clauses mapping)
- [ ] Store clauses in `legal_clauses` table with versioning
- [ ] Implement PDF generation service with error handling
- [ ] Add watermark for draft quotes
- [ ] Create approval stamp for approved quotes
- [ ] Write tests for template rendering with sample data

---

## 6. Workflow Engine

### Decision: **Azure Durable Functions**

### Rationale

1. **Azure Durable Functions Strengths**:
   - **Durable Workflows**: Workflow state persists automatically in Azure Storage; survives server restarts
   - **Long-Running Processes**: Approvals may take hours/days; Durable Functions handles long-running orchestrations natively
   - **Human-in-the-Loop**: Built-in support for human approval steps with external events and timeouts
   - **Retry Logic**: Automatic retries for failed activities with configurable policies
   - **Azure Native**: Seamless integration with other Azure services (Key Vault, Application Insights, Event Grid)
   - **C# Native**: First-class .NET support with async/await patterns and strong typing
   - **Serverless**: Pay-per-execution model, auto-scaling, no infrastructure management

2. **Quote Generation Workflow Example**:
   ```csharp
   [FunctionName("QuoteGenerationOrchestrator")]
   public static async Task<Quote> RunOrchestrator(
       [OrchestrationTrigger] IDurableOrchestrationContext context)
   {
       var quoteRequest = context.GetInput<QuoteRequest>();
       
       // Step 1: Validate feasibility (5 min timeout)
       var feasibility = await context.CallActivityAsync<FeasibilityResult>(
           "ValidateFeasibility", quoteRequest);
       
       // Step 2: Calculate pricing
       var pricing = await context.CallActivityAsync<PricingResult>(
           "CalculatePricing", feasibility);
       
       // Step 3: Check if approval needed
       if (pricing.RequiresApproval)
       {
           // Human approval step - can wait days
           using (var cts = new CancellationTokenSource())
           {
               var approvalTask = context.WaitForExternalEvent<ApprovalResult>("ApprovalReceived");
               var timeoutTask = context.CreateTimer(context.CurrentUtcDateTime.AddHours(48), cts.Token);
               
               var winner = await Task.WhenAny(approvalTask, timeoutTask);
               if (winner == timeoutTask)
               {
                   // Escalate approval
                   await context.CallActivityAsync("EscalateApproval", pricing.ApprovalId);
               }
           }
       }
       
       // Step 4: Generate document
       var document = await context.CallActivityAsync<DocumentResult>(
           "GeneratePdf", pricing);
       
       // Step 5: Create ERP order with retry
       var order = await context.CallActivityWithRetryAsync<ErpOrder>(
           "CreateErpOrder", 
           new RetryOptions(TimeSpan.FromSeconds(30), 3),
           quoteRequest.QuoteId);
       
       return new Quote { /* ... */ };
   }
   ```

3. **Approval Routing**:
   - Dynamic routing based on quote parameters (deal size, discount, custom terms)
   - Parallel approvals when multiple approvers needed (finance + legal)
   - Escalation after timeout (approval request open >48 hours → escalate to manager)
   - Approval history audit trail built into Temporal workflow history

### Alternatives Considered

**Temporal.io**:
- **Pros**: Cloud-agnostic, excellent Python support, powerful workflow replay and debugging
- **Cons**: Requires separate infrastructure (Temporal Server), additional operational complexity, not Azure-native
- **Why Rejected**: While Temporal is excellent for multi-cloud deployments, Azure Durable Functions provides equivalent functionality with better Azure integration and serverless benefits. Only consider Temporal if deploying outside Azure.

**Hangfire (Background Jobs)**:
- **Pros**: Simple .NET library, no external dependencies, easy to add to existing ASP.NET apps
- **Cons**: Not designed for long-running workflows with human-in-the-loop, lacks durable orchestration primitives
- **Why Rejected**: Hangfire excels at simple background job processing (send email, process file), not complex multi-step workflows with approvals lasting days.

**Custom Workflow (State Machine in Database)**:
- **Pros**: Full control, no external dependencies, simple for basic workflows
- **Cons**: Manual implementation of retry logic, timeouts, error handling, workflow versioning; reinventing the wheel
- **Why Rejected**: Building durable workflows is complex. Azure Durable Functions provides battle-tested infrastructure for exactly this use case.

**AWS Step Functions**:
- **Pros**: Managed service, built-in AWS integrations, visual workflow designer
- **Cons**: Vendor lock-in (AWS-only), state limited to 256KB, limited local development
- **Why Rejected**: Deploying to Azure makes AWS Step Functions a poor fit. Durable Functions is the Azure-native equivalent.

### Trade-offs

- **Azure Lock-in**: Durable Functions is Azure-specific; mitigate by keeping business logic in separate libraries
- **Cold Start**: Serverless functions have cold start latency (~1-3 seconds); mitigate with Premium plan or dedicated App Service for production
- **Local Development**: Requires Azure Storage Emulator (Azurite) for local testing
- **Debugging**: Distributed workflows are harder to debug than synchronous code; leverage Application Insights integration

**Implementation Checklist**:
- [ ] Set up Azure Durable Functions project in .NET 8
- [ ] Define `QuoteGenerationOrchestrator` with activity functions
- [ ] Implement approval routing activities
- [ ] Create approval UI (poll orchestration status, raise external events)
- [ ] Set up Application Insights monitoring
- [ ] Write orchestration tests with Durable Functions test framework
- [ ] Document workflow patterns and external event handling

---

## 7. Cloud Platform

### Decision: **Microsoft Azure**

### Rationale

1. **Dynamics 365 Integration Advantage**:
   - Native integration with Dynamics 365 (likely CRM choice for construction/enterprise)
   - Azure AD (Entra ID) for unified authentication across CRM and quote system
   - Microsoft Graph API for advanced Dynamics integrations
   - Azure Logic Apps for lightweight workflow automation (complement to Temporal)

2. **Enterprise-Friendly**:
   - Strong presence in enterprise/construction sector (65% enterprise adoption)
   - Comprehensive compliance certifications (SOC 2, ISO 27001, GDPR)
   - Microsoft support contracts align with enterprise procurement processes
   - Hybrid cloud capabilities (Azure Arc) if on-premise components needed

3. **Recommended Azure Services**:
   - **Compute**: Azure Container Instances or Azure App Service (Python web apps)
   - **Database**: Azure Database for PostgreSQL - Flexible Server
   - **Storage**: Azure Blob Storage (PDF documents, templates)
   - **Secrets**: Azure Key Vault (API keys, database credentials)
   - **Monitoring**: Azure Monitor + Application Insights
   - **Networking**: Azure Virtual Network with Private Endpoints (secure CRM/ERP connectivity)

### Alternatives Considered

**AWS**:
- **Pros**: Largest cloud provider, most mature service ecosystem, superior AI/ML services (SageMaker)
- **Cons**: No native Dynamics 365 integration, requires cross-cloud networking for Microsoft CRM
- **Why Rejected**: If primary CRM is Dynamics 365, Azure provides smoother integration path. Consider AWS if using Salesforce CRM or if team has strong AWS expertise and no Microsoft stack.

**GCP**:
- **Pros**: Best-in-class data analytics (BigQuery), superior Kubernetes (GKE), competitive pricing
- **Cons**: Smallest enterprise market share, weaker enterprise SaaS integrations, least CRM/ERP SDK support
- **Why Rejected**: GCP excels at data analytics but lags in enterprise SaaS integration ecosystem. Choose GCP if analytics is primary workload or existing GCP commitment.

**On-Premise/Hybrid**:
- **Pros**: Data sovereignty, no cloud vendor lock-in, may satisfy compliance requirements
- **Cons**: Higher infrastructure costs, operational burden, slower deployment velocity
- **Why Rejected**: Cloud deployment accelerates time-to-market and reduces operational overhead. Only consider on-premise if regulatory requirements mandate or existing data center with spare capacity.

### Trade-offs

- **Vendor Lock-In**: Azure-specific services (Key Vault, App Service) create switching costs; mitigate by using open-source components where possible (PostgreSQL, Docker, Temporal)
- **Cost**: Cloud costs can exceed on-premise for sustained workloads; implement cost monitoring (Azure Cost Management) and right-sizing
- **Complexity**: Multi-service architecture increases moving parts; use infrastructure-as-code (Terraform) for reproducible deployments
- **Data Egress**: Transferring data out of Azure incurs costs; keep data processing within Azure region

**Implementation Checklist**:
- [ ] Create Azure subscription and resource groups
- [ ] Set up Azure Database for PostgreSQL
- [ ] Configure Azure Blob Storage for PDF storage
- [ ] Deploy Python app to Azure App Service or ACI
- [ ] Set up Azure Key Vault for secrets management
- [ ] Configure Azure AD for authentication
- [ ] Implement Azure Monitor dashboards
- [ ] Set up cost alerts and budgets
- [ ] Use Terraform or Bicep for infrastructure-as-code

---

## 8. Testing Strategy

### Decision: **Pact for Contract Testing + Pytest for Unit/Integration**

### Rationale

1. **Contract Testing with Pact**:
   - **Why Critical**: CRM, ERP, and configuration engine APIs are external dependencies; changes to their APIs can break quote generation
   - **Pact Approach**:
     - Quote system (consumer) defines expectations of CRM API (provider) in Pact contract
     - Run contract tests against mock provider during development
     - Verify provider implements contract (coordinate with CRM team or test against sandbox)
   - **Example Pact Test**:
     ```python
     pact.given('customer exists in CRM') \
         .upon_receiving('request for customer details') \
         .with_request('GET', '/api/accounts/12345') \
         .will_respond_with(200, body={
             'id': '12345',
             'name': 'ACME Construction',
             'tier': 'Premium'
         })
     ```
   - **Benefits**: Catch API breaking changes early, shared contract acts as documentation, enables independent team testing

2. **Pytest for Unit and Integration Tests**:
   - **Unit Tests**: Test pricing logic, feasibility validation, approval routing in isolation
     - Use fixtures for test data
     - Mock external dependencies (CRM, ERP) with pytest-mock
     - Fast feedback (<1 second per test)
   - **Integration Tests**: Test full workflows end-to-end
     - Use testcontainers-python for ephemeral PostgreSQL
     - Use VCR.py to record/replay HTTP interactions with external APIs
     - Slower but comprehensive (test realistic scenarios)

3. **Testing Pyramid**:
   - **Unit Tests (70%)**: Core business logic (pricing calculations, discount rules, clause selection)
   - **Integration Tests (20%)**: Workflow orchestration, database interactions, API endpoints
   - **Contract Tests (5%)**: CRM/ERP API contracts
   - **E2E Tests (5%)**: Full user journeys (create quote → approve → generate PDF)

4. **Additional Testing Tools**:
   - **VCR.py**: Record HTTP interactions once, replay in tests (fast, deterministic)
   - **Hypothesis**: Property-based testing for pricing calculations (fuzz test edge cases)
   - **Locust**: Load testing for API performance (simulate 100+ concurrent users)
   - **pytest-asyncio**: Test async functions (FastAPI endpoints, Temporal activities)

### Alternatives Considered

**Spring Cloud Contract (for Java)**:
- **Pros**: Excellent for JVM ecosystems, tight Spring Boot integration
- **Cons**: Java-specific; team is using Python
- **Why Rejected**: Pact has better Python support and is language-agnostic (can test Python consumer against Java provider).

**Postman Contract Testing**:
- **Pros**: User-friendly GUI, widely known, collections shareable
- **Cons**: Limited to HTTP APIs, manual collection maintenance, not CI-friendly for complex contracts
- **Why Rejected**: Pact provides code-first contracts with automated verification. Postman is better for manual API exploration, not automated contract testing.

**Wiremock for Mocking**:
- **Pros**: Powerful HTTP mocking, standalone server, request matching
- **Cons**: Mocks don't verify provider actually implements contract; unidirectional (no provider verification)
- **Why Rejected**: Wiremock is excellent for mocking but doesn't enforce contracts. Pact ensures both consumer expectations and provider reality align.

**No Contract Testing (Only Integration Tests)**:
- **Pros**: Simpler setup, fewer tools
- **Cons**: Integration tests against sandbox CRM are slow, brittle (sandbox instability), don't catch breaking changes until late
- **Why Rejected**: CRM/ERP integrations are mission-critical. Contract tests provide fast, reliable feedback before hitting external systems.

### Trade-offs

- **Contract Test Maintenance**: Pact contracts require updates when API expectations change; mitigate with regular contract review and versioning
- **Mock Limitations**: Mocks may not capture all real-world behavior (latency, edge cases); complement with occasional sandbox integration tests
- **Test Data Management**: Integration tests need realistic data; use factory libraries (factory_boy) to generate consistent test data
- **CI/CD Time**: Large test suites slow down CI/CD; parallelize tests and run subset on PR (full suite nightly)

**Implementation Checklist**:
- [ ] Install pytest, pytest-asyncio, pytest-mock
- [ ] Set up Pact for CRM adapter contract tests
- [ ] Write unit tests for pricing service (100% coverage target)
- [ ] Create integration tests with testcontainers (PostgreSQL)
- [ ] Configure VCR.py for recording API interactions
- [ ] Set up Hypothesis for property-based testing (pricing edge cases)
- [ ] Create CI pipeline (GitHub Actions or Azure DevOps)
- [ ] Implement pre-commit hooks for test execution
- [ ] Set up code coverage reporting (Codecov or Azure DevOps)
- [ ] Create load tests with Locust (target: 1000 quotes/hour)

---

## Implementation Priority

Based on the decisions above, recommend the following implementation order:

### Phase 0: Foundation (Week 1-2)
1. Set up Azure infrastructure (PostgreSQL, Blob Storage, Key Vault)
2. Initialize Python project (FastAPI, SQLAlchemy, Alembic)
3. Define database schema and run migrations
4. Set up Pytest and CI/CD pipeline

### Phase 1: Core Quote Logic (Week 3-5)
1. Implement pricing calculation service (unit tests first)
2. Build quote data model and repository
3. Create FastAPI endpoints for quote CRUD
4. Implement WeasyPrint + Jinja2 for PDF generation

### Phase 2: CRM Integration (Week 6-7)
1. Create CRMAdapter abstraction
2. Implement SalesforceAdapter (or DynamicsAdapter)
3. Write Pact contract tests
4. Test against CRM sandbox

### Phase 3: Approval Workflow (Week 8-9)
1. Deploy Temporal Server
2. Define QuoteGenerationWorkflow
3. Implement approval routing logic
4. Build approval UI (basic)

### Phase 4: ERP Integration (Week 10-11)
1. Create ERPAdapter abstraction
2. Implement SAP/Oracle adapter
3. Write contract tests for ERP
4. Test order creation in ERP sandbox

### Phase 5: Analytics & Learning (Week 12+)
1. Set up TimescaleDB hypertables
2. Implement win rate tracking
3. Build analytics dashboard
4. Deploy ML model for quote optimization (future)

---

## Risk Mitigation

### High-Risk Areas

1. **CRM/ERP API Changes**: External vendors may change APIs without notice
   - **Mitigation**: Contract tests, API version pinning, quarterly SDK updates, monitor vendor changelogs

2. **Approval Workflow Complexity**: Multi-tier approvals with parallel routing can become complex
   - **Mitigation**: Start with simple serial approvals, iterate to parallel; use Temporal's battle-tested workflow engine

3. **PDF Generation Performance**: Complex multi-page PDFs may be slow
   - **Mitigation**: Generate PDFs asynchronously (Celery), cache common templates, pre-render base layouts

4. **Data Consistency**: Quote acceptance in system but ERP order creation fails
   - **Mitigation**: Implement saga pattern (compensating transactions), idempotency keys, reconciliation jobs

5. **Scale**: System may need to handle 1000+ quotes/day as company grows
   - **Mitigation**: Design for horizontal scaling (stateless APIs, read replicas), monitor performance, load test early

---

## Conclusion

This technology stack provides a robust, enterprise-ready foundation for the agentic quote generation system:

- **C# .NET 8** offers first-class Microsoft ecosystem integration, type safety for financial calculations, and strong enterprise adoption
- **Official SDKs** for Dynamics 365 and Azure services with adapter pattern ensures maintainability
- **Azure SQL or PostgreSQL** provides ACID guarantees for financial data with excellent .NET support
- **QuestPDF or Razor templates** enables maintainable, code-based quote document generation
- **Azure Durable Functions** handles complex approval workflows with serverless scalability and Azure-native durability
- **Microsoft Azure** aligns with Dynamics 365 CRM choice and enterprise requirements
- **Pact.NET contract testing** catches CRM/ERP API breaking changes early

**Next Steps**:
1. Validate assumptions with stakeholders (confirm CRM/ERP systems in use)
2. Prototype critical paths (Dynamics 365 integration, PDF generation, Durable Functions workflow)
3. Size infrastructure requirements (number of users, quote volume)
4. Define success metrics (quote cycle time, system uptime, user adoption)

**Review Cycle**: Revisit technology choices quarterly as system scales and requirements evolve.

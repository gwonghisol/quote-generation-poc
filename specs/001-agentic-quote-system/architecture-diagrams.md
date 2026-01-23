# Architecture Diagrams: Agentic Quote Generation System

**Date**: January 22, 2026  
**Feature**: Agentic Quote Generation System  
**Related Documents**: [spec.md](spec.md) | [plan.md](plan.md) | [data-model.md](data-model.md)

---

## 1. System Context Diagram (Word Document Format)

```mermaid
graph TD
    SR[👤 Sales Representatives]
    APPR[👤 Approvers<br/>Finance • Legal • Executive]
    CUST[👤 Customers]
    
    SR -->|Create & submit quotes| QS
    APPR -->|Approve/reject quotes| QS
    CUST -->|Accept quotes| QS
    
    QS[<b>Agentic Quote System</b><br/>C# .NET 8 + Aspire<br/><br/>Automated Creation<br/>Multi-Level Approvals<br/>ERP Integration<br/>Analytics & Insights]
    
    QS -->|Fetch customer data| CRM
    QS -->|Validate feasibility| CFG
    QS -->|Create sales orders| ERP
    QS -->|Send notifications| EMAIL
    
    CRM[Microsoft Dynamics 365]
    CFG[Product Config Engine]
    ERP[SAP/Oracle ERP]
    EMAIL[Email Service]
    
    style QS fill:#0078d4,stroke:#333,stroke-width:4px,color:#fff
    style SR fill:#50e6ff,stroke:#333,stroke-width:2px
    style APPR fill:#ffa500,stroke:#333,stroke-width:2px
    style CUST fill:#50e6ff,stroke:#333,stroke-width:2px
    style CRM fill:#68217a,stroke:#333,stroke-width:2px,color:#fff
    style ERP fill:#68217a,stroke:#333,stroke-width:2px,color:#fff
    style CFG fill:#68217a,stroke:#333,stroke-width:2px,color:#fff
    style EMAIL fill:#107c10,stroke:#333,stroke-width:2px,color:#fff
```

**Key Benefits**: Standard quotes auto-approved in <2 hours (vs 14-21 days), automated pricing reduces errors, approval routing enforces policies, win rate analytics optimize strategy.

---

## 2. High-Level System Architecture

```mermaid
graph TB
    subgraph "Frontend"
        UI[Sales Rep Portal<br/>React/Blazor]
    end

    subgraph ".NET Aspire AppHost"
        subgraph "API Services"
            API[Quote API<br/>ASP.NET Core]
            WF[Workflow Service<br/>Durable Functions]
        end

        subgraph "Background Services"
            BG[Background Jobs<br/>Hangfire/Azure Functions]
        end

        subgraph "Data Layer"
            DB[(Azure SQL/<br/>PostgreSQL)]
            CACHE[(Redis Cache)]
            BLOB[Azure Blob<br/>Storage]
        end
    end

    subgraph "External Systems"
        CRM[CRM System<br/>Dynamics 365]
        ERP[ERP System<br/>SAP/Oracle]
        CFG[Product Config<br/>Engine]
    end

    subgraph "Azure Platform Services"
        AI[Application<br/>Insights]
        KV[Key Vault]
        SB[Service Bus]
    end

    UI -->|REST API| API
    API -->|Read/Write| DB
    API -->|Cache| CACHE
    API -->|Store PDFs| BLOB
    API -->|Start Workflow| WF
    API -->|OAuth 2.0| CRM
    API -->|REST API| CFG
    
    WF -->|Orchestrate| API
    WF -->|State Storage| BLOB
    
    BG -->|Create Orders| ERP
    BG -->|Retry Queue| DB
    
    API -->|Telemetry| AI
    WF -->|Telemetry| AI
    BG -->|Telemetry| AI
    
    API -->|Secrets| KV
    WF -->|Secrets| KV
    BG -->|Secrets| KV
    
    WF -->|Events| SB
    
    style API fill:#0078d4,stroke:#333,stroke-width:2px,color:#fff
    style WF fill:#0078d4,stroke:#333,stroke-width:2px,color:#fff
    style BG fill:#0078d4,stroke:#333,stroke-width:2px,color:#fff
    style CRM fill:#68217a,stroke:#333,stroke-width:2px,color:#fff
    style ERP fill:#68217a,stroke:#333,stroke-width:2px,color:#fff
    style CFG fill:#68217a,stroke:#333,stroke-width:2px,color:#fff
```

---

## 2. Standard Quote Generation Workflow (P1)

```mermaid
sequenceDiagram
    participant SR as Sales Rep
    participant UI as Frontend
    participant API as Quote API
    participant CRM as Dynamics 365
    participant CFG as Config Engine
    participant PRC as Pricing Service
    participant DOC as Document Service
    participant BLOB as Blob Storage
    participant DB as Database

    SR->>UI: Create Quote
    UI->>API: POST /quotes
    API->>DB: Save Draft Quote
    API-->>UI: 201 Created (quote_id)
    
    SR->>UI: Submit Quote
    UI->>API: POST /quotes/{id}/submit
    
    activate API
    API->>CRM: Get Customer Details
    CRM-->>API: Customer (tier, jurisdiction)
    
    API->>CFG: Validate Feasibility
    CFG-->>API: Feasibility Result
    
    API->>PRC: Calculate Pricing
    activate PRC
    PRC->>DB: Get Pricing Rules
    PRC->>PRC: Apply Volume Discounts
    PRC->>PRC: Calculate Margin
    PRC->>PRC: Check Auto-Approval
    PRC-->>API: Pricing Result (Auto-Approved)
    deactivate PRC
    
    API->>DB: Update Quote (Approved)
    
    API->>DOC: Generate PDF
    activate DOC
    DOC->>DB: Get Legal Clauses
    DOC->>DOC: Render Template
    DOC->>BLOB: Upload PDF
    BLOB-->>DOC: PDF URL
    DOC-->>API: Document Generated
    deactivate DOC
    
    API->>DB: Update Quote (Generated)
    API-->>UI: Quote Ready
    deactivate API
    
    UI-->>SR: Download Quote PDF
    
    Note over SR,DB: Total Time: <2 hours for standard deals
```

---

## 3. Complex Quote Approval Workflow (P2)

```mermaid
sequenceDiagram
    participant SR as Sales Rep
    participant API as Quote API
    participant WF as Durable Functions
    participant APPR as Approval Service
    participant FIN as Finance Approver
    participant EXEC as Executive Approver
    participant EMAIL as Email Service
    participant DB as Database

    SR->>API: Submit Quote (Discount 28%)
    API->>WF: Start Approval Workflow
    
    activate WF
    WF->>APPR: Check Approval Requirements
    activate APPR
    APPR->>APPR: Discount > 25% = Finance
    APPR->>APPR: Deal > $3M = Executive
    APPR-->>WF: [Finance, Executive] Required
    deactivate APPR
    
    WF->>DB: Create Approval Requests
    WF->>EMAIL: Notify Finance Approver
    WF->>EMAIL: Notify Executive Approver
    
    WF->>WF: Wait for Approvals (48hr timeout)
    
    par Finance Approval
        FIN->>API: POST /approvals/{id}/approve
        API->>DB: Update Approval (Approved)
        API->>WF: Signal Finance Approved
    and Executive Approval
        EXEC->>API: POST /approvals/{id}/approve
        API->>DB: Update Approval (Approved)
        API->>WF: Signal Executive Approved
    end
    
    WF->>WF: All Approvals Received
    WF->>API: Generate Quote PDF
    WF->>DB: Update Quote (Approved)
    deactivate WF
    
    API-->>SR: Quote Approved & Ready
    
    Note over WF: Handles timeouts, escalations, rejections
```

---

## 4. ERP Integration & Order Creation (P3)

```mermaid
sequenceDiagram
    participant SR as Sales Rep
    participant API as Quote API
    participant BG as Background Job
    participant ERP as SAP/Oracle ERP
    participant DB as Database
    participant ALERT as Alert Service

    SR->>API: POST /quotes/{id}/accept
    API->>DB: Update Quote (Accepted)
    API->>BG: Queue ERP Order Job
    API-->>SR: Quote Accepted
    
    activate BG
    BG->>DB: Get Quote Details
    BG->>BG: Map Quote to ERP Format
    
    alt ERP Available
        BG->>ERP: Create Sales Order (Idempotency Key)
        ERP-->>BG: Order Created (ERP-123456)
        BG->>ERP: Create Revenue Schedule
        ERP-->>BG: Schedule Created
        BG->>DB: Update Quote (ERP Synced)
        BG->>DB: Save ERP Order Number
        BG-->>SR: Order Confirmation Email
    else ERP Unavailable
        ERP-->>BG: Error (Timeout/500)
        BG->>BG: Retry with Exponential Backoff
        BG->>DB: Log Failure
        BG->>ALERT: Notify Operations Team
        BG->>BG: Reschedule Retry (30s, 1m, 5m)
    end
    deactivate BG
    
    Note over BG,ERP: Idempotency prevents duplicate orders on retry
```

---

## 5. Data Model Entity Relationships

```mermaid
erDiagram
    CUSTOMER ||--o{ QUOTE : places
    USER ||--o{ QUOTE : creates
    QUOTE ||--|{ QUOTE_LINE_ITEM : contains
    QUOTE ||--o{ APPROVAL_REQUEST : requires
    QUOTE ||--o{ QUOTE_LEGAL_CLAUSE : includes
    QUOTE ||--o| SALES_ORDER : generates
    QUOTE ||--o| WIN_RATE_METRIC : tracks
    
    LEGAL_CLAUSE ||--o{ QUOTE_LEGAL_CLAUSE : selected_in
    USER ||--o{ APPROVAL_REQUEST : assigned_to
    SALES_ORDER ||--o{ REVENUE_SCHEDULE_ENTRY : has
    
    CUSTOMER {
        uuid id PK
        string crm_account_id UK
        string name
        enum tier
        string jurisdiction
        string country
    }
    
    QUOTE {
        uuid id PK
        string quote_number UK
        uuid customer_id FK
        enum status
        decimal deal_size
        decimal base_price
        decimal discount_percentage
        decimal final_price
        decimal margin_percentage
        timestamp created_at
        timestamp expires_at
    }
    
    QUOTE_LINE_ITEM {
        uuid id PK
        uuid quote_id FK
        int line_number
        string product_code
        decimal quantity
        decimal unit_price
        decimal net_price
    }
    
    APPROVAL_REQUEST {
        uuid id PK
        uuid quote_id FK
        enum approval_type
        uuid assigned_to FK
        enum status
        timestamp timeout_at
    }
    
    LEGAL_CLAUSE {
        uuid id PK
        string clause_code UK
        string clause_title
        enum clause_category
        string jurisdiction
        bool is_standard
    }
    
    SALES_ORDER {
        uuid id PK
        uuid quote_id FK
        string erp_order_number UK
        enum revenue_schedule_type
        enum erp_sync_status
    }
    
    WIN_RATE_METRIC {
        uuid id PK
        uuid quote_id FK
        enum outcome
        decimal discount_percentage
        int response_time_hours
    }
```

---

## 6. Deployment Architecture (Azure)

```mermaid
graph TB
    subgraph "Azure Cloud"
        subgraph "Compute"
            ACA[Azure Container Apps<br/>.NET Aspire Deployment]
            FUNC[Azure Functions<br/>Durable Functions]
        end
        
        subgraph "Data & Storage"
            SQL[(Azure SQL Database<br/>or PostgreSQL)]
            REDIS[(Azure Cache<br/>for Redis)]
            BLOB[Azure Blob<br/>Storage]
        end
        
        subgraph "Integration"
            APIM[API Management<br/>Optional]
            SB[Service Bus<br/>Event Queue]
        end
        
        subgraph "Security & Monitoring"
            AAD[Azure AD<br/>Authentication]
            KV[Key Vault<br/>Secrets]
            AI[Application Insights<br/>Telemetry]
            LOG[Log Analytics<br/>Workspace]
        end
        
        subgraph "Networking"
            VNET[Virtual Network]
            AG[Application Gateway<br/>WAF]
        end
    end
    
    subgraph "External"
        USERS[Sales Reps<br/>Browsers]
        D365[Dynamics 365]
        SAP[SAP/Oracle ERP]
    end
    
    USERS -->|HTTPS| AG
    AG -->|Route| APIM
    APIM -->|Proxy| ACA
    
    ACA -->|Query| SQL
    ACA -->|Cache| REDIS
    ACA -->|Store PDFs| BLOB
    ACA -->|Trigger| FUNC
    ACA -->|Events| SB
    
    FUNC -->|Read/Write| SQL
    FUNC -->|State| BLOB
    
    ACA -->|OAuth| D365
    FUNC -->|REST| SAP
    
    ACA -->|Authenticate| AAD
    ACA -->|Get Secrets| KV
    ACA -->|Send Telemetry| AI
    FUNC -->|Send Telemetry| AI
    
    AI -->|Store Logs| LOG
    
    VNET -.Contains.- ACA
    VNET -.Contains.- FUNC
    VNET -.Contains.- SQL
    
    style ACA fill:#0078d4,stroke:#333,stroke-width:3px,color:#fff
    style FUNC fill:#0078d4,stroke:#333,stroke-width:3px,color:#fff
    style SQL fill:#107c10,stroke:#333,stroke-width:2px,color:#fff
    style D365 fill:#68217a,stroke:#333,stroke-width:2px,color:#fff
    style SAP fill:#68217a,stroke:#333,stroke-width:2px,color:#fff
```

---

## 7. Component Integration Architecture

```mermaid
graph LR
    subgraph "Presentation Layer"
        UI[Frontend UI<br/>React/Blazor]
    end
    
    subgraph "API Layer"
        API[Quote API<br/>ASP.NET Core]
        AUTH[Auth Middleware<br/>JWT Validation]
        RATE[Rate Limiter<br/>Throttling]
    end
    
    subgraph "Business Logic Layer"
        QUOTE[Quote Service]
        PRICE[Pricing Service]
        APPR[Approval Service]
        DOC[Document Service]
        ANAL[Analytics Service]
    end
    
    subgraph "Integration Layer"
        CRM_ADT[CRM Adapter<br/>ICRMAdapter]
        ERP_ADT[ERP Adapter<br/>IERPAdapter]
        CFG_ADT[Config Adapter<br/>IConfigAdapter]
    end
    
    subgraph "Infrastructure Layer"
        REPO[Repositories<br/>EF Core]
        CACHE[Cache Service<br/>IMemoryCache]
        STORAGE[Storage Service<br/>Blob Client]
    end
    
    subgraph "Cross-Cutting"
        LOG[Logging<br/>ILogger]
        TELEM[Telemetry<br/>OpenTelemetry]
        RESIL[Resilience<br/>Polly]
    end
    
    UI -->|REST| API
    API --> AUTH
    AUTH --> RATE
    RATE --> QUOTE
    RATE --> PRICE
    RATE --> APPR
    RATE --> DOC
    RATE --> ANAL
    
    QUOTE --> REPO
    QUOTE --> CACHE
    QUOTE --> CRM_ADT
    
    PRICE --> REPO
    APPR --> REPO
    
    DOC --> STORAGE
    DOC --> REPO
    
    ANAL --> REPO
    
    CRM_ADT --> RESIL
    ERP_ADT --> RESIL
    CFG_ADT --> RESIL
    
    QUOTE --> LOG
    PRICE --> LOG
    APPR --> LOG
    
    API --> TELEM
    
    style API fill:#0078d4,stroke:#333,stroke-width:2px,color:#fff
    style QUOTE fill:#50e6ff,stroke:#333,stroke-width:2px
    style PRICE fill:#50e6ff,stroke:#333,stroke-width:2px
    style APPR fill:#50e6ff,stroke:#333,stroke-width:2px
```

---

## 8. Pricing Calculation Flow

```mermaid
flowchart TD
    START([Quote Submitted]) --> GET_CUSTOMER[Get Customer Tier]
    GET_CUSTOMER --> GET_RULES[Load Pricing Rules<br/>from Database]
    GET_RULES --> CALC_BASE[Calculate Base Price<br/>Sum of Line Items]
    
    CALC_BASE --> APPLY_TIER{Apply Tier<br/>Discount?}
    APPLY_TIER -->|Premium| TIER_DISC[Apply Tier Multiplier]
    APPLY_TIER -->|Enterprise| TIER_DISC
    APPLY_TIER -->|Standard| VOL_CHECK
    TIER_DISC --> VOL_CHECK{Deal Size?}
    
    VOL_CHECK -->|< $500K| VOL_0[0% Volume Discount]
    VOL_CHECK -->|$500K-$1M| VOL_5[5% Volume Discount]
    VOL_CHECK -->|$1M-$2M| VOL_10[10% Volume Discount]
    VOL_CHECK -->|$2M-$5M| VOL_15[15% Volume Discount]
    VOL_CHECK -->|> $5M| VOL_20[20% Volume Discount]
    
    VOL_0 --> CALC_FINAL
    VOL_5 --> CALC_FINAL
    VOL_10 --> CALC_FINAL
    VOL_15 --> CALC_FINAL
    VOL_20 --> CALC_FINAL[Calculate Final Price<br/>Base - Discounts]
    
    CALC_FINAL --> CALC_MARGIN[Calculate Margin %]
    CALC_MARGIN --> CHECK_MARGIN{Margin >= 15%?}
    
    CHECK_MARGIN -->|Yes| CHECK_DISCOUNT{Discount <= 20%?}
    CHECK_MARGIN -->|No| NEEDS_APPR[Requires Finance<br/>Approval]
    
    CHECK_DISCOUNT -->|Yes| CHECK_SIZE{Deal < $1M?}
    CHECK_DISCOUNT -->|No| NEEDS_APPR
    
    CHECK_SIZE -->|Yes| AUTO_APPROVE[Auto-Approve<br/>Status: Approved]
    CHECK_SIZE -->|No| NEEDS_APPR
    
    NEEDS_APPR --> ROUTE[Route to<br/>Approval Workflow]
    AUTO_APPROVE --> END([Pricing Complete])
    ROUTE --> END
    
    style AUTO_APPROVE fill:#107c10,stroke:#333,stroke-width:2px,color:#fff
    style NEEDS_APPR fill:#ffa500,stroke:#333,stroke-width:2px
    style CALC_FINAL fill:#0078d4,stroke:#333,stroke-width:2px,color:#fff
```

---

## 9. Approval Routing Decision Tree

```mermaid
flowchart TD
    START([Quote Pricing<br/>Complete]) --> CHECK_MARGIN{Margin < 15%?}
    
    CHECK_MARGIN -->|Yes| ADD_FIN_MARGIN[Add Finance<br/>Approval]
    CHECK_MARGIN -->|No| CHECK_DISC
    
    CHECK_DISC{Discount > 25%?} -->|Yes| ADD_FIN_DISC[Add Finance<br/>Approval]
    CHECK_DISC -->|No| CHECK_LEGAL
    
    ADD_FIN_MARGIN --> CHECK_DISC_2{Discount > 25%?}
    CHECK_DISC_2 -->|No| CHECK_LEGAL
    CHECK_DISC_2 -->|Yes| CHECK_LEGAL
    
    ADD_FIN_DISC --> CHECK_LEGAL{Non-Standard<br/>Legal Clauses?}
    
    CHECK_LEGAL -->|Yes| ADD_LEGAL[Add Legal<br/>Approval]
    CHECK_LEGAL -->|No| CHECK_SIZE
    
    ADD_LEGAL --> CHECK_SIZE{Deal Size?}
    CHECK_SIZE -->|> $3M| ADD_EXEC_SIZE[Add Executive<br/>Approval]
    CHECK_SIZE -->|<= $3M| CHECK_DISC_EXEC
    
    CHECK_DISC_EXEC{Discount > 30%?} -->|Yes| ADD_EXEC_DISC[Add Executive<br/>Approval]
    CHECK_DISC_EXEC -->|No| CHECK_AUTO
    
    ADD_EXEC_SIZE --> ROUTE
    ADD_EXEC_DISC --> ROUTE[Route to<br/>Approvers]
    
    CHECK_AUTO{Any Approvals<br/>Required?} -->|Yes| ROUTE
    CHECK_AUTO -->|No| AUTO[Auto-Approve<br/>Generate PDF]
    
    ROUTE --> PARALLEL{Parallel<br/>Routing}
    PARALLEL -->|Finance| FIN[Finance Queue<br/>48hr Timeout]
    PARALLEL -->|Legal| LEG[Legal Queue<br/>48hr Timeout]
    PARALLEL -->|Executive| EXEC[Executive Queue<br/>48hr Timeout]
    
    FIN --> WAIT[Wait for All<br/>Approvals]
    LEG --> WAIT
    EXEC --> WAIT
    
    WAIT --> ALL_DONE{All Approved?}
    ALL_DONE -->|Yes| GENERATE[Generate PDF]
    ALL_DONE -->|No| REJECT[Quote Rejected]
    
    AUTO --> END([Quote Ready])
    GENERATE --> END
    REJECT --> END_REJECT([Quote Failed])
    
    style AUTO fill:#107c10,stroke:#333,stroke-width:2px,color:#fff
    style GENERATE fill:#107c10,stroke:#333,stroke-width:2px,color:#fff
    style REJECT fill:#d13438,stroke:#333,stroke-width:2px,color:#fff
    style ADD_FIN_MARGIN fill:#ffa500,stroke:#333,stroke-width:2px
    style ADD_FIN_DISC fill:#ffa500,stroke:#333,stroke-width:2px
    style ADD_LEGAL fill:#ffa500,stroke:#333,stroke-width:2px
    style ADD_EXEC_SIZE fill:#ff6347,stroke:#333,stroke-width:2px
    style ADD_EXEC_DISC fill:#ff6347,stroke:#333,stroke-width:2px
```

---

## 10. Win Rate Analytics Data Flow

```mermaid
flowchart LR
    subgraph "Data Collection"
        Q1[Quote 1<br/>Won, 10% disc, 24hr]
        Q2[Quote 2<br/>Lost, 25% disc, 72hr]
        Q3[Quote 3<br/>Won, 15% disc, 18hr]
        QN[Quote N<br/>...]
    end
    
    subgraph "ETL Pipeline"
        COLLECT[Collect Quote<br/>Outcomes]
        TRANSFORM[Transform to<br/>Metrics]
        LOAD[Load to<br/>Analytics Table]
    end
    
    subgraph "Analytics Storage"
        TS[(TimescaleDB/<br/>Partitioned Table)]
        AGG[Aggregated<br/>Views]
    end
    
    subgraph "Analysis Engine"
        CORR[Correlation<br/>Analysis]
        SEG[Segmentation<br/>Analysis]
        PRED[Predictive<br/>Modeling]
    end
    
    subgraph "Insights"
        DASH[Analytics<br/>Dashboard]
        REC[Quote<br/>Recommendations]
        ALERT[Alerts &<br/>Trends]
    end
    
    Q1 --> COLLECT
    Q2 --> COLLECT
    Q3 --> COLLECT
    QN --> COLLECT
    
    COLLECT --> TRANSFORM
    TRANSFORM --> LOAD
    LOAD --> TS
    TS --> AGG
    
    AGG --> CORR
    AGG --> SEG
    AGG --> PRED
    
    CORR --> DASH
    SEG --> DASH
    PRED --> REC
    
    CORR --> ALERT
    
    style COLLECT fill:#50e6ff,stroke:#333,stroke-width:2px
    style CORR fill:#0078d4,stroke:#333,stroke-width:2px,color:#fff
    style SEG fill:#0078d4,stroke:#333,stroke-width:2px,color:#fff
    style PRED fill:#0078d4,stroke:#333,stroke-width:2px,color:#fff
    style DASH fill:#107c10,stroke:#333,stroke-width:2px,color:#fff
    style REC fill:#107c10,stroke:#333,stroke-width:2px,color:#fff
```

---

## Diagram Usage Guide

### Viewing Diagrams
These diagrams use Mermaid syntax and can be viewed in:
- **GitHub**: Renders automatically in markdown
- **VS Code**: Install "Markdown Preview Mermaid Support" extension
- **Documentation Sites**: Docusaurus, MkDocs with Mermaid plugin
- **Online**: https://mermaid.live/

### Diagram Descriptions

1. **High-Level System Architecture**: Shows all major components and their relationships
2. **Standard Quote Generation Workflow**: P1 user story sequence for auto-approved quotes
3. **Complex Quote Approval Workflow**: P2 user story with multi-level approvals
4. **ERP Integration & Order Creation**: P3 user story with retry logic
5. **Data Model Entity Relationships**: Database schema visualization
6. **Deployment Architecture**: Azure infrastructure and services
7. **Component Integration Architecture**: Layered architecture with adapters
8. **Pricing Calculation Flow**: Business logic for pricing and auto-approval
9. **Approval Routing Decision Tree**: Decision logic for approval requirements
10. **Win Rate Analytics Data Flow**: P4 user story analytics pipeline

### Related Documents
- [spec.md](spec.md) - Feature specification and requirements
- [plan.md](plan.md) - Implementation plan and project structure
- [data-model.md](data-model.md) - Detailed entity definitions
- [quickstart.md](quickstart.md) - Implementation phasing and timeline
- [research.md](research.md) - Technology decisions and rationale

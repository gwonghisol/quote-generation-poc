# Data Model: Agentic Quote Generation System

**Date**: January 22, 2026  
**Feature**: Agentic Quote Generation System  
**Spec**: [spec.md](spec.md) | **Plan**: [plan.md](plan.md) | **Research**: [research.md](research.md)

## Overview

This document defines the core data entities for the agentic quote generation system. The model supports the full quote lifecycle from CRM opportunity ingestion through approval workflows to ERP order creation and win rate analytics.

---

## Core Entities

### Quote

Represents a proposed sales offer including customer information, solution description, pricing details, legal terms, and lifecycle state.

**Fields**:
- `id` (UUID, primary key): Unique identifier
- `quote_number` (string, unique): Human-readable quote number (e.g., "Q-2026-00123")
- `customer_id` (UUID, foreign key → Customer): Reference to customer
- `opportunity_id` (string): CRM opportunity identifier (for traceability)
- `deal_size` (decimal): Total quoted value in USD
- `status` (enum): Lifecycle state
  - `draft` - Initial creation, data entry in progress
  - `validating_feasibility` - Querying product configuration engine
  - `calculating_pricing` - Applying pricing rules and discounts
  - `pending_approval` - Routed to approvers, waiting for decisions
  - `approved` - All approvals obtained, ready to generate document
  - `generated` - PDF quote generated and ready for customer
  - `sent` - Delivered to customer
  - `accepted` - Customer accepted, ready for ERP sync
  - `erp_synced` - Sales order created in ERP
  - `rejected` - Customer declined
  - `expired` - Validity period lapsed
- `created_at` (timestamp): Creation timestamp
- `created_by` (UUID, foreign key → User): Sales rep who created quote
- `expires_at` (timestamp): Quote expiration date (default 30 days from creation)
- `solution_description` (text): Description of proposed construction solution
- `customer_requirements` (jsonb): Structured customer requirements from CRM
- `competitive_situation` (text): Competitive context (sole source, vs competitors)
- `product_configuration` (jsonb): Validated product/service configuration
- `feasibility_result` (jsonb): Output from product configuration validation
  - `is_feasible` (boolean)
  - `constraints` (array): Any limitations or requirements
  - `custom_engineering_required` (boolean)
- `base_price` (decimal): Price before discounts
- `discount_percentage` (decimal): Applied discount (0-100)
- `discount_amount` (decimal): Dollar value of discount
- `final_price` (decimal): Total after discounts, before taxes
- `margin_percentage` (decimal): Calculated margin
- `customer_tier_used` (enum): Tier used for pricing (Standard, Premium, Enterprise)
- `payment_terms` (string): Payment schedule (e.g., "Net 30", "50% deposit, 50% on completion")
- `quote_document_url` (string): Azure Blob Storage URL for generated PDF
- `erp_order_id` (string, nullable): ERP sales order number (populated after ERP sync)
- `win_loss_status` (enum, nullable): Outcome tracking
  - `won` - Customer accepted and purchased
  - `lost` - Customer declined
  - `abandoned` - No customer response
- `win_loss_reason` (text, nullable): Why quote was won/lost
- `win_loss_recorded_at` (timestamp, nullable): When outcome was recorded

**Relationships**:
- Many-to-one with Customer
- One-to-many with QuoteLineItem
- One-to-many with ApprovalRequest
- Many-to-many with LegalClause (through QuoteLegalClause join table)

**Validation Rules** (from FR-003):
- `customer_id`, `solution_description`, and `deal_size` are required before moving from `draft` status
- `discount_percentage` must be 0-100
- `margin_percentage` must be ≥15% (configurable minimum threshold)
- `expires_at` must be in the future
- Status transitions must follow valid state machine (no jumping from draft to approved)

**Indexes**:
- `customer_id` (frequent filtering by customer)
- `status` (approval queues filter by pending_approval)
- `created_at` (time-based queries for analytics)
- `opportunity_id` (CRM lookups)

---

### Customer

Business entity purchasing construction solutions.

**Fields**:
- `id` (UUID, primary key): Unique identifier
- `crm_account_id` (string, unique): CRM system's customer identifier
- `name` (string): Company name
- `tier` (enum): Customer classification
  - `Standard` - Base pricing, no special terms
  - `Premium` - Preferred pricing, expedited approvals
  - `Enterprise` - Custom pricing, strategic relationship
- `jurisdiction` (string): State/region for legal clause selection (e.g., "CA", "TX", "NY")
- `country` (string): Country code (e.g., "US", "CA")
- `annual_volume` (decimal, nullable): Historical annual spend (used for tier classification)
- `contact_email` (string): Primary contact email
- `contact_phone` (string): Primary contact phone
- `erp_account_id` (string, nullable): ERP system's customer account number
- `created_at` (timestamp): Record creation
- `updated_at` (timestamp): Last modification

**Relationships**:
- One-to-many with Quote

**Validation Rules**:
- `name`, `tier`, `jurisdiction`, and `country` are required
- `tier` assignment should align with volume thresholds:
  - Standard: <$500K annual volume
  - Premium: $500K-$2M annual volume
  - Enterprise: >$2M annual volume

**Indexes**:
- `crm_account_id` (CRM lookups)
- `tier` (pricing rule queries)
- `jurisdiction` (legal clause selection)

---

### QuoteLineItem

Individual products or services included in a quote.

**Fields**:
- `id` (UUID, primary key): Unique identifier
- `quote_id` (UUID, foreign key → Quote): Parent quote
- `line_number` (integer): Order within quote (1, 2, 3...)
- `product_code` (string): Product/service identifier from catalog
- `description` (string): Line item description
- `quantity` (decimal): Quantity
- `unit` (string): Unit of measure (e.g., "units", "sq ft", "hours")
- `unit_price` (decimal): Price per unit
- `extended_price` (decimal): quantity × unit_price
- `discount_percentage` (decimal): Line-level discount (0-100)
- `net_price` (decimal): Extended price after discount

**Relationships**:
- Many-to-one with Quote

**Validation Rules**:
- `quote_id`, `product_code`, `quantity`, and `unit_price` are required
- `quantity` must be > 0
- `extended_price` = `quantity` × `unit_price`
- `net_price` = `extended_price` × (1 - `discount_percentage`/100)

**Indexes**:
- `quote_id` (retrieve all line items for a quote)
- `product_code` (product analytics)

---

### ApprovalRequest

Workflow item tracking required approvals for non-standard quotes.

**Fields**:
- `id` (UUID, primary key): Unique identifier
- `quote_id` (UUID, foreign key → Quote): Quote requiring approval
- `approval_type` (enum): Why approval is needed
  - `finance_pricing` - Discount exceeds threshold or margin below minimum
  - `legal_terms` - Non-standard legal clauses
  - `executive_deal_size` - Deal size exceeds executive threshold
- `assigned_to` (UUID, foreign key → User): Approver
- `status` (enum): Approval state
  - `pending` - Awaiting decision
  - `approved` - Approver accepted
  - `rejected` - Approver declined
  - `escalated` - Timeout, escalated to higher authority
- `created_at` (timestamp): Request creation
- `updated_at` (timestamp): Last status change
- `decision_at` (timestamp, nullable): When approval/rejection recorded
- `decision_rationale` (text, nullable): Approver's comments
- `escalation_level` (integer): Escalation count (0 = initial, 1+ = escalated)
- `timeout_at` (timestamp): When request expires and escalates

**Relationships**:
- Many-to-one with Quote
- Many-to-one with User (assigned_to)
- Many-to-one with User (decided_by, not shown - could add)

**Validation Rules** (from FR-019, FR-020):
- Finance approval required when `discount_percentage` >25% OR `margin_percentage` <15%
- Legal approval required for material contract changes (non-standard clauses flagged)
- Executive approval required when `deal_size` >$3M OR `discount_percentage` >30%
- `timeout_at` default: 48 hours from creation

**State Transitions**:
- `pending` → `approved` (approver accepts)
- `pending` → `rejected` (approver declines)
- `pending` → `escalated` (timeout expires with no decision)

**Indexes**:
- `quote_id` (get all approvals for a quote)
- `assigned_to`, `status` (approver's pending queue)
- `created_at` (time-based tracking)

---

### PricingRule

Business logic defining how quotes are priced.

**Fields**:
- `id` (UUID, primary key): Unique identifier
- `rule_name` (string): Descriptive name (e.g., "Enterprise Tier Base Discount")
- `rule_type` (enum): Category of rule
  - `customer_tier_factor` - Multiplier based on customer tier
  - `volume_discount` - Discount based on deal size
  - `product_discount` - Specific product promotions
  - `margin_floor` - Minimum acceptable margin
- `customer_tier` (enum, nullable): Applies to Standard/Premium/Enterprise (null = all)
- `min_deal_size` (decimal, nullable): Minimum deal size for rule to apply
- `max_deal_size` (decimal, nullable): Maximum deal size for rule to apply
- `discount_percentage` (decimal, nullable): Discount to apply
- `margin_threshold` (decimal, nullable): Minimum margin percentage
- `priority` (integer): Execution order (lower number = higher priority)
- `is_active` (boolean): Whether rule is currently applied
- `effective_from` (date): When rule becomes active
- `effective_to` (date, nullable): When rule expires
- `created_at` (timestamp): Record creation
- `created_by` (UUID, foreign key → User): Who defined the rule

**Relationships**:
- None (referenced by pricing engine logic)

**Validation Rules**:
- For `volume_discount` rules: `min_deal_size` and `discount_percentage` required
- Volume discount tiers (from FR-009):
  - <$500K: 0%
  - $500K-$1M: 5%
  - $1M-$2M: 10%
  - $2M-$5M: 15%
  - >$5M: 20%
- `priority` must be unique among active rules of same type

**Indexes**:
- `rule_type`, `is_active` (pricing engine queries)
- `customer_tier` (tier-specific lookups)
- `effective_from`, `effective_to` (date range filtering)

---

### LegalClause

Pre-defined contract terms specific to jurisdictions and contract types.

**Fields**:
- `id` (UUID, primary key): Unique identifier
- `clause_code` (string, unique): Short identifier (e.g., "CA-LIABILITY-STD")
- `clause_title` (string): Human-readable title (e.g., "California Liability Cap - Standard")
- `clause_text` (text): Full legal language
- `clause_category` (enum): Type of clause
  - `liability` - Liability limitations
  - `payment_terms` - Payment and invoicing
  - `dispute_resolution` - Arbitration/jurisdiction
  - `warranties` - Warranty terms
  - `indemnification` - Indemnification provisions
  - `termination` - Contract termination rights
- `jurisdiction` (string): State/region where applicable (e.g., "CA", "TX", "ALL")
- `min_contract_value` (decimal, nullable): Minimum deal size for this clause
- `max_contract_value` (decimal, nullable): Maximum deal size for this clause
- `is_standard` (boolean): Whether this is default clause or requires legal approval
- `version` (integer): Clause version (for tracking revisions)
- `is_active` (boolean): Whether clause is currently used
- `effective_from` (date): When clause becomes active
- `created_at` (timestamp): Record creation
- `created_by` (UUID, foreign key → User): Legal team member who created clause

**Relationships**:
- Many-to-many with Quote (through QuoteLegalClause)

**Validation Rules** (from FR-014, FR-015):
- `clause_code`, `clause_title`, `clause_text`, and `jurisdiction` are required
- Non-standard clauses (`is_standard` = false) trigger legal approval requirement
- Must have at least one active clause for each category per jurisdiction

**Indexes**:
- `jurisdiction`, `clause_category`, `is_active` (clause selection query)
- `is_standard` (approval routing logic)

---

### QuoteLegalClause

Join table linking quotes to selected legal clauses.

**Fields**:
- `quote_id` (UUID, foreign key → Quote): Quote
- `legal_clause_id` (UUID, foreign key → LegalClause): Selected clause
- `clause_order` (integer): Display order in quote document

**Relationships**:
- Many-to-one with Quote
- Many-to-one with LegalClause

**Indexes**:
- `quote_id` (get all clauses for a quote)

---

### SalesOrder

ERP transaction created from accepted quote.

**Fields**:
- `id` (UUID, primary key): Unique identifier
- `quote_id` (UUID, foreign key → Quote): Source quote
- `erp_order_number` (string, unique): ERP-generated order number
- `customer_erp_id` (string): Customer account in ERP
- `order_date` (date): Order creation date
- `total_amount` (decimal): Total order value
- `revenue_schedule_type` (enum): How revenue is recognized
  - `immediate` - Full recognition on delivery
  - `milestone` - Recognized at project milestones
  - `time_based` - Recognized over contract period
- `payment_terms` (string): Terms from quote
- `erp_sync_status` (enum): Integration state
  - `pending` - Queued for ERP creation
  - `processing` - API call in progress
  - `success` - Order created successfully
  - `failed` - Integration error
- `erp_sync_attempted_at` (timestamp): Last sync attempt
- `erp_sync_error` (text, nullable): Error message if failed
- `created_at` (timestamp): Record creation

**Relationships**:
- One-to-one with Quote
- One-to-many with RevenueScheduleEntry

**Validation Rules** (from FR-026):
- `quote_id`, `customer_erp_id`, `total_amount`, and `revenue_schedule_type` are required
- `total_amount` must match `quote.final_price`
- Cannot create sales order if quote status is not `accepted`

**Indexes**:
- `quote_id` (lookup order for a quote)
- `erp_order_number` (ERP reconciliation)
- `erp_sync_status` (retry queue for failed syncs)

---

### RevenueScheduleEntry

Revenue recognition schedule for a sales order.

**Fields**:
- `id` (UUID, primary key): Unique identifier
- `sales_order_id` (UUID, foreign key → SalesOrder): Parent order
- `milestone_name` (string, nullable): Description of milestone (for milestone-based)
- `scheduled_date` (date): When revenue is recognized
- `amount` (decimal): Revenue amount for this entry
- `percentage_of_total` (decimal): Percent of total order value
- `is_recognized` (boolean): Whether revenue has been recorded in ERP
- `recognized_at` (timestamp, nullable): When revenue was posted

**Relationships**:
- Many-to-one with SalesOrder

**Validation Rules** (from FR-027):
- Sum of all `amount` for a sales_order_id must equal order's `total_amount`
- Sum of all `percentage_of_total` must equal 100%
- For milestone-based: require `milestone_name`

**Indexes**:
- `sales_order_id` (get full schedule for an order)
- `scheduled_date`, `is_recognized` (revenue reporting)

---

### WinRateMetric

Analytics data correlating deal parameters with outcomes.

**Fields**:
- `id` (UUID, primary key): Unique identifier
- `quote_id` (UUID, foreign key → Quote): Analyzed quote
- `outcome` (enum): Quote result (won, lost, abandoned)
- `discount_percentage` (decimal): Discount offered
- `response_time_hours` (integer): Hours from creation to customer delivery
- `competitive_situation` (string): Competitors involved
- `deal_size_bucket` (enum): Size category
  - `small` - <$500K
  - `medium` - $500K-$1M
  - `large` - $1M-$2M
  - `extra_large` - >$2M
- `customer_tier` (enum): Standard/Premium/Enterprise
- `margin_percentage` (decimal): Final margin
- `recorded_at` (timestamp): When outcome was recorded

**Relationships**:
- Many-to-one with Quote

**Validation Rules**:
- `quote_id`, `outcome`, `discount_percentage`, and `response_time_hours` are required
- Only created when quote reaches terminal state (won, lost, abandoned)

**Indexes**:
- `outcome`, `deal_size_bucket`, `customer_tier` (analytics queries)
- `recorded_at` (time-series analysis)

---

### User

System users (sales reps, approvers, admins).

**Fields**:
- `id` (UUID, primary key): Unique identifier
- `email` (string, unique): User email (Azure AD identity)
- `full_name` (string): Display name
- `role` (enum): User role
  - `sales_rep` - Creates quotes
  - `finance_approver` - Approves pricing exceptions
  - `legal_approver` - Approves contract terms
  - `executive_approver` - Approves large deals
  - `admin` - System administration
- `is_active` (boolean): Account status
- `created_at` (timestamp): Record creation

**Relationships**:
- One-to-many with Quote (created_by)
- One-to-many with ApprovalRequest (assigned_to)

**Validation Rules** (from FR-035, FR-036):
- `email`, `full_name`, and `role` are required
- Email must match Azure AD authenticated user

**Indexes**:
- `email` (authentication lookups)
- `role`, `is_active` (approval routing)

---

## Entity Relationships Summary

```
Customer (1) ──────── (*) Quote
                        ├── (*) QuoteLineItem
                        ├── (*) ApprovalRequest ──────── (1) User
                        ├── (*) QuoteLegalClause ──────── (1) LegalClause
                        ├── (1) SalesOrder ──────── (*) RevenueScheduleEntry
                        └── (1) WinRateMetric

User (1) ──────── (*) Quote (created_by)
     └──────── (*) ApprovalRequest (assigned_to)

PricingRule (standalone, referenced by pricing engine)
LegalClause (*) ──────── (*) Quote (through QuoteLegalClause)
```

---

## State Machines

### Quote Status State Machine

Valid transitions:
- `draft` → `validating_feasibility`
- `validating_feasibility` → `calculating_pricing` (feasibility passed)
- `validating_feasibility` → `draft` (feasibility failed, needs modification)
- `calculating_pricing` → `pending_approval` (approval required)
- `calculating_pricing` → `approved` (auto-approved)
- `pending_approval` → `approved` (all approvals obtained)
- `pending_approval` → `rejected` (any approval rejected)
- `approved` → `generated` (PDF created)
- `generated` → `sent` (delivered to customer)
- `sent` → `accepted` (customer accepts)
- `sent` → `rejected` (customer declines)
- `sent` → `expired` (validity period lapsed)
- `accepted` → `erp_synced` (ERP order created)

### ApprovalRequest Status State Machine

Valid transitions:
- `pending` → `approved`
- `pending` → `rejected`
- `pending` → `escalated`
- `escalated` → `approved`
- `escalated` → `rejected`

---

## Database Schema Notes

**Technology**: PostgreSQL 15+

**Special Column Types**:
- `jsonb` for semi-structured data: `customer_requirements`, `product_configuration`, `feasibility_result`
- `enum` types for constrained values (mapped to PostgreSQL ENUM or check constraints)
- `UUID` for all primary keys (better for distributed systems and security)

**Audit Trail**:
All tables include `created_at` timestamp. Critical tables (Quote, ApprovalRequest, SalesOrder) should have audit log triggers capturing all changes with user and timestamp.

**Partitioning Strategy**:
- `WinRateMetric` table: Partition by `recorded_at` (monthly partitions) for analytics performance
- `Quote` table: Consider partitioning by `created_at` if volume exceeds millions of records

**Soft Deletes**:
Consider adding `deleted_at` (timestamp, nullable) to Quote, Customer, User for audit trail instead of hard deletes.

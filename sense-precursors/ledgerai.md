> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: ledgerai-dev
description: "LedgerAI — Automated Accounting Intelligence with double-entry bookkeeping, journal entries, chart of accounts, reconciliation, tax planning, and financial statements. MANDATORY TRIGGERS: Building accounting features, double-entry bookkeeping, journal entries, chart of accounts, bank reconciliation, tax categorization, financial statements (P&L, balance sheet, cash flow), invoice/AR tracking, transaction-to-journal mapping"
---

# LedgerAI — Automated Accounting Intelligence

## Vision
LedgerAI is the vertical integration layer between SpendSense transaction intelligence and GAAP-compliant double-entry bookkeeping. Every transaction automatically becomes a journal entry, maintaining full audit trail, tax categorization, and financial reporting capability. Built for freelancers, small businesses, and individuals who need both spending intelligence and accounting accuracy.

## Core Vertical Integration
- **SpendSense → Journal Entries**: Transaction flow directly into double-entry journal entries with automatic debit/credit matching
- **BizPulse → Invoicing**: Project data generates invoices, tracks AR, ages receivables, automates payment reminders
- **Tax Intelligence**: Entries categorized for Schedule C, 1099 income, deductible expenses, quarterly estimated taxes
- **Financial Statements**: Real-time P&L, balance sheet, cash flow statement from journal entries

## 6 Intelligence Engines

### 1. Auto-Journal Engine
**Transform transactions into journal entries automatically**
- Debit/credit matching and balancing validation
- Multi-line entries for split transactions (e.g., paycheck → checking + savings + taxes)
- Recurring entry templates for fixed costs (rent, subscriptions)
- Chart of accounts mapping with conflict resolution
- Amount rounding and precision handling
- Journal entry reversal for corrections
- Data model: `JournalEntry`, `JournalLine`, `EntryTemplate`

### 2. Chart of Accounts Engine
**Auto-generate and maintain chart of accounts**
- Intelligent account generation from SpendSense categories
- GAAP-aligned account hierarchy: Assets, Liabilities, Equity, Revenue, Expenses
- Sub-accounts and cost centers (e.g., Marketing Expenses → Social Media, Paid Ads)
- Account numbering system (1000-1999 Assets, 2000-2999 Liabilities, etc.)
- Depreciation schedule tracking for asset accounts
- Contra-accounts (e.g., Accumulated Depreciation)
- Data model: `Account`, `AccountType`, `Subaccount`

### 3. Reconciliation Engine
**Match bank statements to journal entries**
- Reconciliation workflow: pending → matched → reconciled → variance flagged
- Auto-match on amount + date (within 3-day window)
- Multi-match resolution for grouped transactions
- Outstanding checks and deposits in transit
- Bank fee categorization and posting
- Variance analysis and investigation workflow
- Statement import (CSV, OFX, Plaid integration)
- Data model: `Reconciliation`, `ReconciliationLine`, `MatchedEntry`

### 4. Tax Intelligence Engine
**Categorize entries for tax compliance**
- Schedule C mapping (income, COGS, expenses by category)
- 1099-NEC/1099-MISC income categorization
- Deductible expense verification (business vs personal)
- Non-deductible expense flagging
- Tax-deferred account tracking (SEP IRA, Solo 401k)
- Quarterly estimated tax calculation with safe harbor rules
- Year-end tax summary generation
- State and local tax categorization
- Data model: `TaxCategory`, `TaxEntry`, `EstimatedTax`

### 5. Financial Statement Engine
**Generate financial statements on demand**
- P&L statement: revenue - COGS - operating expenses = net income
- Balance Sheet: assets = liabilities + equity (equation validation)
- Cash Flow Statement: operating, investing, financing activities
- Multi-period comparison (YTD, last 12 months, custom ranges)
- Trend analysis: growth rates, margins, ratios
- Variance explanations: flagged unusual items
- Department/cost center P&L
- Data model: `FinancialStatement`, `StatementLine`, `Variance`

### 6. Invoice & AR Engine
**Generate invoices from projects and track payments**
- Invoice generation from BizPulse projects (description, hourly/fixed rate)
- Invoice numbering and templates
- Payment terms and due date calculation
- AR aging report: current, 30+, 60+, 90+ days overdue
- Payment receipt posting and reconciliation
- Late payment reminders (automated or manual)
- Write-off tracking for bad debt
- Data model: `Invoice`, `InvoiceLineItem`, `Payment`, `ARAccount`

## Data Models

```python
# Core accounting entities
class Account:
    id: UUID
    code: str  # e.g., "1010" for Cash
    name: str  # e.g., "Cash - Checking"
    account_type: str  # "Asset", "Liability", "Equity", "Revenue", "Expense"
    parent_id: Optional[UUID]  # For sub-accounts
    debit_balance: bool  # Account normally has debit or credit balance
    is_active: bool
    created_at: datetime

class JournalEntry:
    id: UUID
    entry_date: date
    description: str  # e.g., "PayPal transfer from SpendSense"
    source_type: str  # "transaction", "invoice", "manual", "recurring"
    source_id: Optional[str]  # Reference to SpendSense transaction
    is_reconciled: bool
    is_posted: bool
    created_at: datetime

class JournalLine:
    id: UUID
    entry_id: UUID
    account_id: UUID
    debit_amount: Decimal  # Null if credit
    credit_amount: Decimal  # Null if debit
    description: str  # Optional line-level detail
    line_order: int  # For multi-line entries
    tax_category: Optional[str]  # "deductible_expense", "1099_income", etc.

class Reconciliation:
    id: UUID
    account_id: UUID
    statement_date: date
    beginning_balance: Decimal
    ending_balance: Decimal
    cleared_amount: Decimal
    status: str  # "in_progress", "reconciled", "variance_flagged"
    variance_amount: Decimal
    notes: str
    created_at: datetime

class TaxCategory:
    id: UUID
    code: str  # e.g., "schedule_c_income"
    name: str
    deductible: bool
    quarterly_relevant: bool
    description: str
```

## SpendSense Integration

### Transaction Feed to Journal Entry Pipeline
1. **Listen** to SpendSense transaction webhook
2. **Classify** with AI: determine accounts, entry type, tax category
3. **Split** multi-account transactions (e.g., paycheck splits)
4. **Create** journal entry with lines
5. **Post** to ledger after manual review (or auto-post if confidence > 95%)
6. **Archive** transaction context for audit trail

### Confidence Scoring
- Recurring transaction match: +20 points
- Clear category mapping: +15 points
- Amount validation: +10 points
- Multiple accounts: -5 points (requires review)
- Confidence threshold: 90% for auto-post, 60% for flagged review

## BizPulse Integration

### Project → Invoice Pipeline
1. **Link** BizPulse project to invoice
2. **Pull** project name, hours, rate, client
3. **Generate** invoice with line items
4. **Post** revenue entry: debit AR, credit revenue
5. **Track** payment: debit cash, credit AR when received

### Client Portal
- Client sees invoice status, payment history, project milestones
- Automated payment reminders (1-7 days before due, overdue alerts)

## B2B Features

### Multi-Entity Accounting
- Separate ledgers per business entity (sole proprietor, LLC, C-corp)
- Consolidated P&L across entities (optional)
- Entity-level reconciliation and tax prep

### Approval Workflows
- Entry approval by level: $0-1000 auto-post, $1000-10000 manager review, $10000+ CFO approval
- Variance approval: reconciliation gaps > $500 require review

### Audit & Compliance
- Immutable audit log: every entry creation/modification/deletion logged
- IP address, user, timestamp, reason tracked
- Export audit trail for CPA review or tax filing
- Tamper detection: hash verification on critical entries

## Performance Considerations
- Index on `entry_date`, `account_id`, `source_id` for fast filtering
- Cache chart of accounts (rarely changes)
- Materialized views for P&L and balance sheet (pre-calculate monthly)
- Archival strategy: entries older than 3 years moved to cold storage

## Error Handling
- Unbalanced entry detection: debit != credit → error + retry
- Missing account mapping: flag for manual resolution
- Duplicate entry detection: within 2 minutes + same amount + same accounts
- Orphaned line items: cleanup on entry deletion cascade

## Future Extensions
- Multi-currency support with exchange rate handling
- Consolidated reporting across multiple entities
- Budgeting and forecast vs actual analysis
- Fixed asset depreciation schedules
- Deferred revenue and subscription accounting
- Grant accounting and nonprofit compliance (Form 990)

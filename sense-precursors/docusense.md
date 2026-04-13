> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: docusense-dev
description: DocuSense development — Universal document intelligence hub that classifies, extracts, organizes, and connects documents across the entire ecosystem. The document ingestion layer for all apps.
---

# DocuSense Development Skill

## Overview

DocuSense is the universal document brain for the entire ecosystem. It processes any document that enters — receipts, invoices, insurance EOBs, contracts, medical records, school forms — classifies it, extracts structured data, and routes it to relevant apps. Every document becomes searchable, linkable, and actionable across the entire system.

**Core Problem**: Documents accumulate in email, downloads folder, filing cabinets. Users don't know what they have, can't find what they need, and duplicate information across systems. DocuSense is the single source of truth for all documents in the ecosystem.

---

## Six Intelligence Engines

### 1. Document Classification Engine
**Purpose**: Identify document type and route to appropriate app(s) for processing.

**Capabilities**:
- Document type detection: Insurance policy, receipt, invoice, contract, tax document, medical record, school form, warranty, lease agreement, etc
- Confidence scoring: How confident is the classification?
- Multi-category detection: Some documents fit multiple categories
- Automated routing: Send to appropriate app (HealthGuard for insurance, SpendSense for receipts, BizPulse for invoices)
- User override: User can manually classify if auto-detection wrong
- Context awareness: Same document type might be routed differently based on context

**Data Model**:
```
Document:
  - document_id: UUID
  - user_id: UUID
  - file_name: str
  - file_type: enum(pdf | image | scanned | email_attachment | etc)
  - file_size_bytes: integer
  - upload_date: datetime
  - upload_source: enum(manual_upload | email | cloud_import | scan | etc)
  - source_app: str (if uploaded from another app)
  - status: enum(processing | classified | routed | archived)
  - created_at: datetime

DocumentClassification:
  - classification_id: UUID
  - document_id: UUID
  - detected_document_type: enum(insurance_policy | receipt | invoice | contract | tax_form | medical_record | school_form | warranty | lease | government_form | utility_bill | bank_statement | credit_card_statement | other)
  - primary_document_type: str (if multiple matches, which is primary?)
  - secondary_document_types: List[str] (if applicable)
  - confidence_score: float (0-1, how confident in classification?)
  - classification_method: enum(auto_detected | manual | user_corrected)
  - detected_by: str (which AI model or rule?)
  - user_corrected: bool (did user override?)
  - user_correction_date: datetime
  - created_at: datetime

DocumentRouting:
  - routing_id: UUID
  - document_id: UUID
  - target_app: str (HealthGuard | SpendSense | BizPulse | PolicyPilot | etc)
  - routing_reason: str (why is this being sent to this app?)
  - routing_status: enum(pending | routed | processed | error)
  - routed_date: datetime
  - processed_by_app_date: datetime
  - error_message: str (if routing failed)
  - user_approved_routing: bool (did user confirm this should go to this app?)
```

**Integration Points**:
- All apps: Documents routed to relevant apps based on type
- Input: User uploads document
- Output: Classified document → routed to target app(s)

---

### 2. Data Extraction Engine
**Purpose**: Pull structured data from unstructured documents.

**Capabilities**:
- Receipt extraction: Merchant, date, items, amounts, tax, total
- Invoice extraction: Invoice number, vendor, line items, payment terms, due date
- Insurance policy extraction: Policy number, coverage types, deductibles, effective dates, exclusions
- Contract extraction: Parties, effective dates, key terms, renewal clauses, termination clauses
- Medical record extraction: Patient info, provider, diagnosis, procedures, medications
- Tax document extraction: Filing status, income, deductions, credits, tax ID
- Generic extraction: For unknown document types, pull dates, amounts, names, key terms
- Table extraction: If document contains tables, preserve structure

**Data Model**:
```
ExtractedData:
  - extraction_id: UUID
  - document_id: UUID
  - document_type: str
  - extracted_fields: JSONObject
    - (varies by document type)
  - extraction_confidence: float (0-1 overall)
  - field_confidence: Object (confidence for each field)
  - extraction_method: enum(ocr | rule_based | llm | manual)
  - manual_verification_needed: bool (user should verify this?)
  - user_verified: bool
  - user_corrections: List[Correction]
    - field: str
    - extracted_value: str
    - corrected_value: str
    - correction_date: datetime
  - created_at: datetime

ReceiptExtraction:
  - extraction_id: UUID
  - document_id: UUID
  - merchant_name: str
  - merchant_address: str
  - transaction_date: date
  - total_amount: float
  - subtotal: float
  - tax_amount: float
  - tax_rate: float
  - items: List[Item]
    - description: str
    - quantity: float
    - unit_price: float
    - item_total: float
    - category: str (inferred)
  - payment_method: str
  - receipt_number: str
  - confidence: float

InvoiceExtraction:
  - extraction_id: UUID
  - document_id: UUID
  - invoice_number: str
  - invoice_date: date
  - due_date: date
  - vendor_name: str
  - vendor_id: str (if identified)
  - bill_to: str (customer name)
  - line_items: List[LineItem]
    - description: str
    - quantity: float
    - unit_price: float
    - amount: float
  - subtotal: float
  - tax: float
  - total: float
  - payment_terms: str
  - notes: str
  - recurring: bool (is this recurring?)

InsurancePolicyExtraction:
  - extraction_id: UUID
  - document_id: UUID
  - policy_number: str
  - policy_holder_name: str
  - effective_date: date
  - expiration_date: date
  - renewal_date: date
  - coverage_types: List[str]
  - deductibles: Object
  - copays: Object
  - exclusions: List[str]
  - claim_contact: str
  - confidence: float
```

**Integration Points**:
- SpendSense: Receipt and invoice extraction feeds transaction data
- HealthGuard: Insurance policy extraction
- BizPulse: Invoice extraction for business tracking
- PolicyPilot: Insurance and contract extraction
- All apps: Structured data available for analysis

---

### 3. Document Summarization Engine
**Purpose**: Generate summaries at configurable detail levels.

**Capabilities**:
- Ultra-brief: 1 sentence summary (e.g., "Dental insurance policy, $1500 deductible")
- Brief: 3-5 sentences with key details
- Detailed: Full summary with all sections covered
- Structured summary: Organized by sections (coverage, exclusions, key dates, etc)
- Plain language translation: Simplify complex language
- Highlight key changes: For contract renewals, what changed from previous version?
- Focus summaries: Summarize only what's relevant to specific apps

**Data Model**:
```
DocumentSummary:
  - summary_id: UUID
  - document_id: UUID
  - summary_type: enum(ultra_brief | brief | detailed | structured)
  - summary_text: text
  - reading_level: enum(simple | standard | technical)
  - generated_by: enum(llm | template | manual)
  - key_points: List[str]
  - important_dates: List[ImportantDate]
    - date: date
    - description: str
    - urgency: enum(low | medium | high | critical)
  - important_amounts: List[Amount]
    - amount: float
    - description: str
  - key_terms_defined: List[TermDefinition]
    - term: str
    - definition: str
  - action_items: List[str] (what should user do about this document?)
  - warnings: List[str] (potential issues or gotchas)
  - created_at: datetime

CustomSummaryTemplate:
  - template_id: UUID
  - user_id: UUID
  - document_type: str
  - template_name: str
  - include_sections: List[str] (which sections matter for this template?)
  - exclude_sections: List[str]
  - focus_areas: List[str] (what to emphasize?)
  - reading_level: str
  - format: enum(bullets | paragraphs | structured)
```

**Integration Points**:
- User coaching: Summaries teach users what matters in each document
- Cross-app display: Each app shows relevant summary

---

### 4. Contradiction Detection Engine
**Purpose**: Find conflicts between documents.

**Capabilities**:
- Policy conflict detection: Two insurance policies covering same thing differently
- Contract conflict: Different contracts state contradictory terms
- Information conflict: Same person has conflicting info across documents
- Date/timeline conflict: Inconsistent dates or effective periods
- Amount conflict: Same transaction reported with different amounts
- Obligation conflict: One contract says X, another says Y about same obligation
- Severity assessment: Is this a serious conflict that needs resolution?

**Data Model**:
```
ContradictionDetected:
  - contradiction_id: UUID
  - user_id: UUID
  - document_ids: List[UUID] (which documents conflict?)
  - contradiction_type: enum(policy_coverage | contract_terms | information | date | amount | obligation)
  - field_in_conflict: str (what field has the contradiction?)
  - value_in_doc_1: str
  - value_in_doc_2: str
  - contradiction_description: str (what's the issue?)
  - severity: enum(low | medium | high | critical)
  - resolution_suggestion: str (what should user do?)
  - impact: str (what does this contradiction mean?)
  - created_at: datetime

ContradictionResolution:
  - resolution_id: UUID
  - contradiction_id: UUID
  - resolved_date: datetime
  - resolution_method: enum(user_clarification | document_update | official_source_consulted)
  - resolution_notes: str
  - authoritative_value: str (which value is correct?)
```

**Integration Points**:
- PolicyPilot: Insurance policy contradictions
- All apps: Any cross-document conflicts flagged

---

### 5. Document Timeline Engine
**Purpose**: Build chronological narratives from document collections.

**Capabilities**:
- Timeline construction: Order documents by date, show progression
- Event sequencing: Track how situation evolved over time
- Contract evolution: How has this contract changed over multiple versions?
- Claims history: Document progression for insurance claims
- Medical timeline: Patient's medical records in order
- Relationship timeline: How has relationship with vendor/client evolved?
- Trend identification: Patterns visible when documents arranged chronologically
- Gap identification: Are there gaps in the sequence (missing documents)?

**Data Model**:
```
DocumentTimeline:
  - timeline_id: UUID
  - user_id: UUID
  - timeline_type: enum(contract_evolution | claims_history | medical_progression | vendor_relationship | insurance_history | general)
  - entity_name: str (e.g., "Blue Cross Health Insurance")
  - entity_type: str (company, product, relationship, etc)
  - start_date: date
  - end_date: date
  - documents_in_timeline: List[TimelineEntry]
    - document_id: UUID
    - date: date
    - title: str
    - event_description: str
  - key_events: List[Event]
    - date: date
    - event: str
    - significance: str
  - changes_over_time: List[Change]
    - from_date: date
    - to_date: date
    - what_changed: str
  - timeline_narrative: text (prose description of evolution)
  - gaps_detected: List[Gap]
    - expected_document_type: str
    - expected_date_range: str
    - why_this_gap_matters: str
  - created_at: datetime

ContractEvolution:
  - evolution_id: UUID
  - user_id: UUID
  - contract_name: str
  - version_count: integer (how many versions exist?)
  - versions_ordered: List[Version]
    - version_number: integer
    - document_id: UUID
    - effective_date: date
    - key_changes_from_prior: List[str]
    - additions: List[str]
    - removals: List[str]
    - modifications: List[str]
  - summary_of_evolution: str (how has contract evolved overall?)
  - current_version: integer
  - latest_update_date: date
```

**Integration Points**:
- PolicyPilot: Contract evolution tracking
- HealthGuard: Insurance history timeline
- BizPulse: Vendor relationship timeline
- User coaching: Show how relationship/policy has evolved

---

### 6. Smart Filing Engine
**Purpose**: Auto-organize, tag, and link documents to relevant contexts.

**Capabilities**:
- Automatic folder organization: Group by document type, date, vendor, or user-defined categories
- Intelligent tagging: Auto-tag documents (insurance, 2024 taxes, home expenses, medical, etc)
- Document linking: Link related documents (insurance policy + claim + EOB)
- Vendor identification: Recognize vendors and group their documents
- Cross-app linking: Automatically link documents to relevant app entities
- Retention tracking: Know how long to keep documents based on type
- Archive management: Intelligently archive old documents while keeping accessible
- Search optimization: Tags and organization enable fast retrieval

**Data Model**:
```
DocumentFile:
  - file_id: UUID
  - document_id: UUID
  - user_id: UUID
  - folder_structure: List[str] (path: ["2024", "Insurance", "Medical"])
  - auto_generated_folder: bool (was folder created automatically?)
  - custom_folder_path: str (if user created custom path)
  - tags: List[Tag]
    - tag: str
    - tag_type: enum(category | vendor | date_range | project | urgency | status)
    - auto_generated: bool
  - linked_documents: List[UUID] (related documents)
  - linked_entities: List[LinkedEntity]
    - entity_type: str (app, person, vendor, project)
    - entity_id: UUID
    - app_name: str (if app entity)
    - relationship: str (how is this document related?)
  - retention_requirement: enum(permanent | 7_years | 5_years | 3_years | 1_year | 6_months)
  - retention_expiration_date: date
  - archival_date: date (if archived)
  - created_at: datetime

SmartFolder:
  - folder_id: UUID
  - user_id: UUID
  - folder_name: str
  - folder_type: enum(auto_generated | custom)
  - folder_path: str
  - organization_rule: str (how are documents organized in this folder?)
  - document_count: integer
  - date_range: Object (what date range do documents span?)
  - auto_cleanup_schedule: str (when to archive/delete old docs?)

VendorFile:
  - vendor_id: UUID
  - user_id: UUID
  - vendor_name: str
  - vendor_category: str (insurance | utility | supplier | contractor)
  - documents_with_vendor: List[UUID]
  - relationship_status: enum(active | inactive | archived)
  - last_document_date: date
  - first_document_date: date
  - total_documents: integer
  - total_spending_with_vendor: float (if tracked)
```

**Integration Points**:
- All apps: Documents organized and accessible across ecosystem
- SpendSense: Vendor files linked to spending
- PolicyPilot: Insurance documents organized with policies
- BizPulse: Vendor documents linked to client/project
- User coaching: Help users understand document organization

---

## Data Privacy & Security

### Document Storage
- All documents encrypted at rest (AES-256)
- Encrypted in transit (TLS)
- Backup encrypted (offline redundancy)
- User can request deletion (documents + extracted data permanently deleted)

### Sensitive Information Handling
- SSN, account numbers detected and masked in displays
- Medical records marked as PHI-equivalent, extra protections
- Financial documents encrypted more heavily
- Audit log of who accessed what documents

### Data Minimization
- Extract only necessary data from documents
- Don't store full document if structured data already exists
- User control: What data is extracted and stored

---

## Data Model Summary

**Primary Tables**:
- `documents` — File metadata and upload info
- `document_classification` — Document type and routing
- `extracted_data` — Structured data from documents
- `document_summaries` — Auto-generated summaries
- `document_contradictions` — Conflicts detected
- `document_timeline` — Chronological relationships
- `document_filing` — Organization and tags

**Integration Tables**:
- `document_to_app_routing` — Links to app entities
- `document_relationships` — Links between related documents
- `vendor_files` — Vendor document collections

---

## User Coaching Examples

### For Document Upload
**Scenario**: User uploads insurance policy PDF.
```
"DOCUMENT RECEIVED: Blue Cross Insurance Policy

Classification: Health Insurance Policy ✓ (confidence: 98%)

EXTRACTED DATA:
  Policy Number: BC123456789
  Effective Date: 2024-03-01
  Deductible: $1,500
  Out-of-Pocket Max: $7,000

Where should this go?
  ✓ HealthGuard: Insurance policy analysis & coverage tracking
  → Sending there now

Next steps:
  • HealthGuard will analyze coverage and exclusions
  • You'll get a plain-language summary of what's covered
  • Renewal date (2025-02-28) will be tracked"
```

### For Document Organization
**Scenario**: User reviews auto-organization.
```
"I've organized your documents into folders:

📁 2024
  📁 Insurance (12 documents)
    📄 Health Insurance Policy (Blue Cross)
    📄 Dental Insurance Policy (Delta)
    📄 Car Insurance Policy (State Farm)
  📁 Taxes
    📄 1099 forms
    📄 W-2 forms
  📁 Medical Records
    📄 Doctor visits (3)
    📄 Lab results
    📄 Prescriptions

✓ This organization can be changed anytime. Want a different structure?"
```

### For Timeline Tracking
**Scenario**: User views evolution of health insurance coverage.
```
"INSURANCE POLICY TIMELINE

2022-01-01: Original Blue Cross Policy
  Coverage: Basic medical, $2,000 deductible
  Premium: $350/month

2023-01-01: Policy Renewal
  → Deductible increased: $2,000 → $2,500
  → Premium unchanged: $350/month
  ⚠ Coverage change noted

2024-01-01: Policy Renewal
  → Deductible decreased: $2,500 → $1,500 (improvement!)
  → Premium increased: $350 → $380/month
  → Added dental rider

2024-03-15: Employer Coverage Update
  → You switched to employer plan
  → Blue Cross lapsed (coverage ended)

→ ACTION: You have 30 days to elect COBRA or other coverage if needed."
```

---

## MVP Feature Set (Phase 1)

**Core**:
1. Document upload (PDF, image files)
2. Automatic document type classification
3. Basic receipt extraction (merchant, date, total)
4. Smart filing: Auto-organization into folders by type/date
5. Basic tagging: Auto-tag by document type and date
6. Simple search: Find documents by type, date, vendor
7. Document deletion with confirmation

**Essential Integrations**:
- Input: Accept documents from all sources
- Output: Route to HealthGuard, SpendSense, PolicyPilot
- Basic bidirectional linking (if user approves)

**Not MVP** (Phase 2):
- Advanced OCR for scanned documents
- Intelligent extraction (invoices, policies, contracts)
- Contradiction detection
- Document timeline and evolution tracking
- Vendor relationship timelines
- Automated cross-app linking
- Retention policy enforcement
- Document version control

---

## Integration Architecture

### With SpendSense
- **Data Flow**: Receipts and invoices uploaded → DocuSense extracts → SpendSense imports transactions
- **Intelligence**: Automatic receipt processing reduces manual data entry
- **Example**: Receipt photo → DocuSense extracts merchant/amount/date → Auto-added to SpendSense

### With HealthGuard
- **Data Flow**: Insurance policies, medical records, EOBs uploaded → DocuSense classifies and extracts
- **Intelligence**: Insurance data organized, accessible to HealthGuard for analysis
- **Example**: Insurance policy → DocuSense extracts coverage → HealthGuard displays in benefits analysis

### With PolicyPilot
- **Data Flow**: Insurance policies, contracts uploaded → DocuSense routes to PolicyPilot
- **Intelligence**: PolicyPilot can compare multiple policies, extract coverage details
- **Example**: 2 insurance policies → DocuSense routes both → PolicyPilot creates comparison

### With BizPulse
- **Data Flow**: Invoices received and sent, receipts, contracts uploaded
- **Intelligence**: DocuSense extracts invoice data → BizPulse tracks expenses and income
- **Example**: Invoice from vendor → DocuSense extracts amount/date → BizPulse logs as business expense

### With All Apps
- **Data Flow**: Documents are universal ingestion layer for all apps
- **Intelligence**: Each app can search DocuSense for relevant documents
- **Example**: MindBridge requests all health-related documents → DocuSense finds insurance, medical records

---

## Implementation Patterns

### Progressive Extraction
1. Initial classification (confident, fast)
2. Basic extraction (structured fields)
3. Optional advanced extraction (detailed analysis)
4. User validation (confirm extracted data)

### Privacy by Design
- Documents stored separately from extracted data (user can delete document, keep data)
- Sensitive info masked by default
- User controls what's extracted and shared
- Audit log of all access

### Universal Search
Documents searchable from any app. Example: BizPulse searches "all documents mentioning client X" across DocuSense library.

### Organized by Default
Auto-organization happens immediately. Users can reorganize anytime without consequences.

---

## Success Metrics

**For Users**:
- Time to find document: Reduced from minutes to seconds
- Manual data entry: Documents reduce need to manually input data to apps
- Document organization: Users know where all documents are stored
- Confidence: Users know they have complete document collection

**For Business**:
- Classification accuracy: % of documents correctly classified
- Extraction accuracy: % of extracted fields correct
- User adoption: % of users regularly using DocuSense
- Cross-app integration: % of documents routed to relevant apps

---

## Technology Stack

**Backend**: FastAPI + PostgreSQL + Redis
- Document storage: S3 or equivalent cloud storage (encrypted)
- OCR: Tesseract or AWS Textract for scanned documents
- Classification: LLM-powered (Claude for semantic classification) + rule-based patterns
- Data extraction: LLM + regex + custom parsers by document type
- Summarization: Claude for plain language summaries
- Search: Full-text search with filtering by type, date, vendor

**Frontend**: Next.js 15 + React
- Upload interface: Drag-and-drop, mobile camera support
- Document viewer: PDF viewer with annotations
- Search interface: Filter by type, date, vendor, tags
- Filing interface: Drag-and-drop reorganization
- Summary display: Toggle between brief/detailed views

**Integrations**: APIs to SpendSense, HealthGuard, PolicyPilot, BizPulse, MindBridge, SkillForge

---

## Phase 2: Advanced Features

**Intelligent Extraction**:
- Full insurance policy extraction (all coverages, exclusions, terms)
- Contract extraction (parties, terms, renewal clauses)
- Medical record parsing (diagnosis, procedures, medications)
- Tax document extraction (income, deductions, credits)

**Document Intelligence**:
- Contradiction detection (conflicting info across documents)
- Timeline creation (contract evolution, claims progression)
- Trend analysis (spending patterns, claim frequency)
- Retention management (auto-archive old documents)

**Advanced Organization**:
- ML-powered tagging (beyond simple categories)
- Smart grouping (related documents automatically linked)
- Vendor intelligence (all docs from vendor X automatically linked)
- Compliance organization (organize by retention requirements)

**Ecosystem Features**:
- Automatic linking (documents auto-linked to relevant apps without user approval)
- Cross-app intelligence (insights visible across apps)
- Unified search (search all documents + all app data from single search)
- Document-triggered workflows (e.g., new insurance policy → automatic analysis + comparison)


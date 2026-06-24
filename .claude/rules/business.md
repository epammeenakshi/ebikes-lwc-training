# Business Processes & Domain

## Overview
E-Bikes LWC supports three core business domains: **product discovery** (resellers browse and filter the e-bike catalog), **order management** (resellers build orders and submit them to manufacturing), and **customer support** (cases are raised against specific products). A Platform Event bridge connects Salesforce to the manufacturing system.

---

## Core Flows

### 1. Product Discovery (Product Explorer)

**Trigger**: Reseller opens the Product Explorer tab in the EBikes app  
**Actors**: Reseller sales rep  

```mermaid
flowchart TD
    A[Open Product Explorer Tab] --> B[productFilter renders filter panel]
    B --> C{User applies filters}
    C -->|Search key / Category / Level / Material / Max Price| D[LMS publishes ProductsFiltered message]
    D --> E[productTileList receives filter via LMS]
    E --> F[ProductController.getProducts called via @wire]
    F --> G[Paginated results returned - 9 per page]
    G --> H[productTile cards rendered]
    H --> I{User clicks tile}
    I --> J[LMS publishes ProductSelected message]
    J --> K[productCard renders product detail panel]
    K --> L{User clicks navigate icon}
    L --> M[Navigate to Product Record Page]
```

**Business Rules**:
- Page size is fixed at 9 products
- Filters are cumulative (AND logic): search key, max price, category, level, material
- Filter state is communicated via Lightning Message Service (`ProductsFiltered` channel), not direct parent-child props

---

### 2. Order Building (Order Record Page)

**Trigger**: Reseller opens a Reseller Order record  
**Actors**: Reseller sales rep  

```mermaid
flowchart TD
    A[Open Order__c Record] --> B[orderBuilder loads — product list on left, basket on right]
    B --> C[User searches/browses products in productTileList]
    C --> D[User drags productTile into order basket]
    D --> E[Drop event creates Order_Item__c record]
    E --> F[orderItemTile renders in basket]
    F --> G[User edits Qty S / M / L and Price per item]
    G --> H[Custom event bubbles up to orderBuilder]
    H --> I[orderBuilder recalculates order totals]
    I --> J{User submits order}
    J --> K[Status__c set to 'Submitted to Manufacturing']
    K --> L[Manufacturing_Event__e Platform Event published]
    L --> M[orderStatusPath updates progress indicator]
```

**Steps**:
1. **Load Order** — orderBuilder wires to `OrderController.getOrderItems(orderId)`, rendering existing line items
2. **Browse Products** — left panel uses `ProductController.getProducts` with search; `ProductsFiltered` LMS message drives filter
3. **Drag Product to Basket** — HTML5 Drag-and-Drop API; drop creates `Order_Item__c` with default Qty S=1, M=1, L=1
4. **Edit Line Item** — `orderItemTile` fires custom events for qty/price changes; `orderBuilder` accumulates totals
5. **Submit** — Status changes to `Submitted to Manufacturing`; Platform Event fires for downstream manufacturing system

**Outcome**: Order_Item__c records linked to Order__c; Manufacturing_Event__e fired with `Order_Id__c` and `Status__c`

**Business Rules**:
- BR-001: Account__c is required on Order__c (Restrict delete on Account)
- BR-002: Order_Item__c sharing is ControlledByParent (inherits from Order__c)
- BR-003: Order status is a restricted picklist — transitions must follow the defined lifecycle
- BR-004: Manufacturing_Event__e publishes after transaction commit (PublishAfterCommit)

---

### 3. Order Status Lifecycle

**Trigger**: Status__c field updated on Order__c

```mermaid
stateDiagram-v2
    [*] --> Draft: Order created
    Draft --> Submitted_to_Manufacturing: Reseller submits
    Submitted_to_Manufacturing --> Approved_by_Manufacturing: Manufacturing approves
    Approved_by_Manufacturing --> In_Production: Production starts
```

`orderStatusPath` LWC renders this lifecycle as a progress indicator on the Order Record Page.

---

### 4. Product Case Creation

**Trigger**: Customer or support agent opens a Product record page  
**Actors**: Customer support agent  

**Steps**:
1. Agent opens Product Record Page
2. `createCase` LWC renders a case creation form
3. Agent selects `Case_Category__c` (Mechanical / Electrical / Electronic / Structural / Other)
4. Case is created with `Product__c` lookup populated automatically
5. Case appears in `My Cases` list view

**Business Rules**:
- BR-005: Case.Product__c is a Lookup (SetNull on product delete — case survives)
- BR-006: Case_Category__c classifies the defect type for routing/reporting

---

## Edge Cases & Exceptions

### Empty Order Basket
- **Trigger**: Order__c has no Order_Item__c children
- **Handling**: orderBuilder renders empty basket message; user must drag at least one product before submitting

### Product Family Not Assigned
- **Trigger**: Product__c.Product_Family__c is null
- **Handling**: `similarProducts` LWC will return no results (queries by familyId); no error shown

### Manufacturing Event Failure
- **Trigger**: Platform Event publish fails post-commit
- **Handling**: Salesforce platform retry mechanism applies; no custom compensating transaction in codebase

---

## Business Rules Summary

| Rule ID | Rule | Applies To | Enforcement |
|---------|------|------------|-------------|
| BR-001 | Account is required on Order | Order__c | Required field + Restrict delete on Account |
| BR-002 | Order Item shares parent's access | Order_Item__c | ControlledByParent sharing model |
| BR-003 | Order status is restricted to defined values | Order__c.Status__c | Restricted picklist |
| BR-004 | Manufacturing event fires post-commit only | Manufacturing_Event__e | publishBehavior: PublishAfterCommit |
| BR-005 | Case survives product deletion | Case.Product__c | deleteConstraint: SetNull |
| BR-006 | Case category classifies defect type | Case.Case_Category__c | Restricted picklist |

---

## Domain Glossary

### Core Objects

| Term | Definition | Example |
|------|------------|---------|
| **Product** (`Product__c`) | An individual e-bike SKU in the catalog | "Electra X1" |
| **Product Family** (`Product_Family__c`) | A grouping of related products by category | "Mountain Series" |
| **Reseller Order** (`Order__c`) | A purchase order submitted by a reseller account | O-00042 |
| **Order Item** (`Order_Item__c`) | A single product line on a Reseller Order | OI-000127 |
| **Manufacturing Event** (`Manufacturing_Event__e`) | Platform Event signalling order submission to manufacturing | — |

### Statuses & States

| Object | Status | Meaning |
|--------|--------|---------|
| Order__c | Draft | Order created, not yet submitted |
| Order__c | Submitted to Manufacturing | Reseller has submitted; awaiting manufacturing review |
| Order__c | Approved by Manufacturing | Manufacturing has accepted the order |
| Order__c | In Production | Bikes are actively being built |

### Product Attributes

| Field | Values | Meaning |
|-------|--------|---------|
| Category__c | Mountain, Commuter | Riding style / terrain type |
| Level__c | Beginner, Enthusiast, Racer | Rider skill/experience level |
| Material__c | Aluminum, Carbon | Frame material |
| Frame/Handlebar/Seat/Waterbottle Color | white, red, blue, green | Cosmetic configuration |
| MSRP | Currency (6,0) | Manufacturer's Suggested Retail Price |

### Case Categories

| Value | Meaning |
|-------|---------|
| Mechanical | Physical/moving part failure |
| Electrical | Wiring, connectors, power issues |
| Electronic | Software, display, sensors |
| Structural | Frame, fork, structural integrity |
| Other | Catch-all |

### Abbreviations

| Abbreviation | Full Term | Context |
|--------------|-----------|---------|
| LWC | Lightning Web Component | UI component framework |
| LMS | Lightning Message Service | Cross-component pub/sub channel |
| MSRP | Manufacturer's Suggested Retail Price | Product__c pricing field |
| OWD | Organisation-Wide Default | Sharing model baseline |
| CDC | Change Data Capture | `ChangeEvents_Order_ChangeEvent` channel member |

---

*Source: Local metadata analysis — force-app/main/default/ (objects, lwc, classes, prompts)*
*Generated: 2026-06-24*

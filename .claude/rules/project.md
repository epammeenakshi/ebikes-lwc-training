# Project Overview

## Project Name
E-Bikes LWC — Salesforce Lightning Web Components sample application for an electric bicycle reseller management system.

## Problem Statement
Resellers of electric bicycles need a unified Salesforce platform to browse the product catalog, build customer orders with accurate sizing and pricing, track manufacturing status, and handle product support cases — without separate systems for each workflow.

## Goals & Objectives
1. Demonstrate advanced Lightning Web Components patterns (inter-component communication, drag-and-drop, pagination, LMS)
2. Provide a fully working e-bike reseller sales and order management experience on the Salesforce platform
3. Enable resellers to build and submit orders to manufacturing from within Salesforce
4. Surface product support case creation directly from product pages
5. Serve as a Trailhead reference application for LWC best practices (API v65.0 / Spring '25)

## Key Stakeholders
| Role | Responsibility |
|------|----------------|
| Reseller Sales Rep | Browse product catalog, build orders, manage account relationships |
| Manufacturing Team | Receive orders via Platform Events, update order status through production stages |
| Customer Support | Log and categorise product cases by issue type |
| Salesforce Developer | Primary audience — learning LWC patterns from the codebase |

## Target Users
- **Primary**: Reseller sales reps — browse products, build orders, track manufacturing progress
- **Secondary**: Customer support agents — create and manage product-related cases
- **Tertiary**: Salesforce developers — study LWC component patterns and architecture

## Constraints & Assumptions

### Technical Constraints
- No managed package namespace (blank namespace in sfdx-project.json)
- Source API Version: 65.0 (Spring '25)
- Single package directory: `force-app/`
- Manufacturing integration uses Platform Events only (no external API callout)

### Business Constraints
- Orders flow to manufacturing via `Manufacturing_Event__e` Platform Event (high-volume, publish-after-commit)
- Order status lifecycle is one-directional: Draft → Submitted → Approved → In Production
- Product quantities are tracked in three sizes: S, M, L per order line item

### Assumptions
- Accounts represent reseller companies (not end customers)
- Products are physical e-bikes; configuration fields (Motor, Battery, Frame Color, etc.) describe hardware specs
- Cases are product defect/support requests, not general service requests

## Success Criteria
- [ ] Reseller can discover products via filtered, paginated Product Explorer
- [ ] Reseller can build an order by dragging products into an order basket
- [ ] Order submitted to manufacturing fires a Platform Event visible to the manufacturing system
- [ ] Support case can be created and linked to a specific product from the product record page
- [ ] Account map LWC renders reseller location context

## Key Integrations
- `Manufacturing_Event__e` Platform Event — bridges Salesforce orders to the manufacturing system
- `platformEventChannelMember: ChangeEvents_Order_ChangeEvent` — CDC for order changes
- Salesforce Experience Cloud (E-Bikes Community site, `E_Bikes.network-meta.xml`)

## Application Structure
| Component | Purpose |
|-----------|---------|
| `EBikes` Lightning App | Primary internal Sales app |
| `Product_Explorer` FlexiPage | Product browsing tab |
| `Product_Record_Page` FlexiPage | Product detail with similar products, case creation |
| `Order_Record_Page` FlexiPage | Order builder with drag-and-drop product basket |
| `Account_Record_Page` FlexiPage | Account view with map |
| E-Bikes Experience Site | Customer-facing community |

---

*Source: Local metadata analysis of force-app/main/default/*
*Generated: 2026-06-24*

---
paths: ["**/*.object-meta.xml", "**/*.field-meta.xml", "**/*.cls", "**/*.js"]
---

# Data Model

## Overview

| Metric | Count |
|--------|-------|
| Custom Objects | 4 (`Product__c`, `Product_Family__c`, `Order__c`, `Order_Item__c`) |
| Platform Events | 1 (`Manufacturing_Event__e`) |
| Standard Object Extensions | 1 (Case — 2 custom fields) |
| Custom Fields (total) | 26 custom fields across all objects |
| Relationships | 5 (3 Lookup, 1 MasterDetail, 1 Lookup on Case) |
| Record Types | 0 |
| Validation Rules | 0 in source control |
| Namespace | None (blank) |

---

## Entity Relationship Diagram

```mermaid
erDiagram
    Account ||--o{ Order__c : "places (Account__c)"
    Product_Family__c ||--o{ Product__c : "groups (Product_Family__c)"
    Order__c ||--|{ Order_Item__c : "contains (Order__c MasterDetail)"
    Product__c ||--o{ Order_Item__c : "ordered via (Product__c)"
    Product__c ||--o{ Case : "reported in (Product__c)"

    Product_Family__c {
        Text Name "Product Family Name (PK)"
        Picklist Category__c "Commuter | Hybrid | Mountain"
        TextArea Description__c
    }

    Product__c {
        Text Name "Product Name (PK)"
        Lookup Product_Family__c
        Picklist Category__c "Mountain | Commuter"
        Picklist Level__c "Beginner | Enthusiast | Racer"
        Picklist Material__c "Aluminum | Carbon"
        Currency MSRP__c "(6,0)"
        LongTextArea Description__c "(1000)"
        Url Picture_URL__c
        Text Battery__c "(100)"
        Text Charger__c "(100)"
        Text Motor__c "(100)"
        Text Fork__c "(100)"
        Text Front_Brakes__c "(100)"
        Text Rear_Brakes__c "(100)"
        Picklist Frame_Color__c "white|red|blue|green"
        Picklist Handlebar_Color__c "white|red|blue|green"
        Picklist Seat_Color__c "white|red|blue|green"
        Picklist Waterbottle_Color__c "white|red|blue|green"
    }

    Order__c {
        AutoNumber Name "O-{00000}"
        Lookup Account__c "Required — Restrict delete"
        Picklist Status__c "Draft|Submitted|Approved|In Production"
    }

    Order_Item__c {
        AutoNumber Name "OI-{000000}"
        MasterDetail Order__c "Required"
        Lookup Product__c "SetNull on delete"
        Currency Price__c "(6,0)"
        Number Qty_S__c "default 1"
        Number Qty_M__c "default 1"
        Number Qty_L__c "default 1"
    }
```

---

## Objects

### Product_Family__c

**Label**: Product Family  
**Plural**: Product Families  
**Sharing**: ReadWrite  
**Reports**: Disabled  
**Description**: Groups products into category families (Mountain, Commuter, Hybrid)

#### Fields

| API Name | Label | Type | Required | Notes |
|----------|-------|------|----------|-------|
| Name | Product Family Name | Text | Yes (name field) | |
| Category__c | Category | Picklist | No | Commuter, Hybrid, Mountain |
| Description__c | Description | TextArea | No | |

#### Relationships
None (parent object — looked up from Product__c)

---

### Product__c

**Label**: Product  
**Plural**: Products  
**Sharing**: ReadWrite  
**Reports**: Enabled  
**Search**: Disabled  
**View Override**: `Product_Record_Page` FlexiPage (Large form factor)

#### Fields

| API Name | Label | Type | Required | Notes |
|----------|-------|------|----------|-------|
| Name | Product Name | Text | Yes (name field) | |
| Product_Family__c | Product Family | Lookup → Product_Family__c | No | SetNull on delete |
| Category__c | Category | Picklist | No | Mountain, Commuter |
| Level__c | Level | Picklist | No | Beginner, Enthusiast, Racer |
| Material__c | Material | Picklist | No | Aluminum, Carbon |
| MSRP__c | MSRP | Currency(6,0) | No | Manufacturer's Suggested Retail Price |
| Description__c | Description | LongTextArea(1000) | No | 5 visible lines |
| Picture_URL__c | Picture URL | URL | No | Used by productTile / productCard |
| Battery__c | Battery | Text(100) | No | Hardware spec |
| Charger__c | Charger | Text(100) | No | Hardware spec |
| Motor__c | Motor | Text(100) | No | Hardware spec |
| Fork__c | Fork | Text(100) | No | Hardware spec |
| Front_Brakes__c | Front Brakes | Text(100) | No | Hardware spec |
| Rear_Brakes__c | Rear Brakes | Text(100) | No | Hardware spec |
| Frame_Color__c | Frame Color | Picklist | No | white, red, blue, green |
| Handlebar_Color__c | Handlebar Color | Picklist | No | white, red, blue, green |
| Seat_Color__c | Seat Color | Picklist | No | white, red, blue, green |
| Waterbottle_Color__c | Waterbottle Color | Picklist | No | white, red, blue, green |

#### Relationships

| Type | Field | Target | On Delete |
|------|-------|--------|-----------|
| Lookup (child) | Product_Family__c | Product_Family__c | SetNull |
| Lookup (parent) | Case.Product__c | Case | SetNull on Case side |
| Lookup (parent) | Order_Item__c.Product__c | Order_Item__c | SetNull on OI side |

#### Key Query Pattern (from ProductController)
```apex
SELECT Id, Name, MSRP__c, Description__c, Category__c, Level__c, Picture_URL__c, Material__c
FROM Product__c
WHERE Category__c IN :categories AND Level__c IN :levels AND Material__c IN :materials
  AND MSRP__c <= :maxPrice AND Name LIKE :key
WITH USER_MODE
ORDER BY Name LIMIT 9 OFFSET :offset
```

---

### Order__c

**Label**: Reseller Order  
**Plural**: Reseller Orders  
**Name Field**: AutoNumber `O-{00000}`  
**Sharing**: ReadWrite (External: Private)  
**Reports**: Enabled  
**View Override**: `Order_Record_Page` FlexiPage (Large form factor)

#### Fields

| API Name | Label | Type | Required | Notes |
|----------|-------|------|----------|-------|
| Name | Order Number | AutoNumber | — | Format: O-{00000} |
| Account__c | Account | Lookup → Account | Yes | deleteConstraint: Restrict |
| Status__c | Status | Picklist | Yes | Default: Draft |

#### Status Picklist Values (Restricted)

| Value | Default | Meaning |
|-------|---------|---------|
| Draft | Yes | Order being built |
| Submitted to Manufacturing | No | Sent to manufacturing |
| Approved by Manufacturing | No | Manufacturing accepted |
| In Production | No | Bikes being built |

#### Relationships

| Type | Field | Target | Notes |
|------|-------|--------|-------|
| Lookup (child) | Account__c | Account | Required; Restrict delete on Account |
| MasterDetail (parent) | Order_Item__c.Order__c | Order_Item__c | Cascade delete |

---

### Order_Item__c

**Label**: Order Item  
**Plural**: Order Items  
**Name Field**: AutoNumber `OI-{000000}`  
**Sharing**: ControlledByParent  
**Reports**: Disabled  

#### Fields

| API Name | Label | Type | Required | Notes |
|----------|-------|------|----------|-------|
| Name | Order Item Number | AutoNumber | — | Format: OI-{000000} |
| Order__c | Reseller Order | MasterDetail → Order__c | Yes | relationshipOrder: 0; not reparentable |
| Product__c | Product | Lookup → Product__c | No | SetNull on product delete |
| Price__c | Price | Currency(6,0) | No | Line item price |
| Qty_S__c | S | Number(3,0) | No | Small size qty; default 1 |
| Qty_M__c | M | Number(3,0) | No | Medium size qty; default 1 |
| Qty_L__c | L | Number(3,0) | No | Large size qty; default 1 |

#### Key Query Pattern (from OrderController)
```apex
SELECT Id, Qty_S__c, Qty_M__c, Qty_L__c, Price__c,
       Product__r.Name, Product__r.MSRP__c, Product__r.Picture_URL__c
FROM Order_Item__c
WHERE Order__c = :orderId
WITH USER_MODE
```

---

### Manufacturing_Event__e (Platform Event)

**Label**: Manufacturing Event  
**Plural**: Manufacturing Events  
**Event Type**: HighVolume  
**Publish Behavior**: PublishAfterCommit  
**Description**: Fires when an order is submitted to manufacturing; consumed by the external manufacturing system

#### Fields

| API Name | Label | Type | Required | Notes |
|----------|-------|------|----------|-------|
| Order_Id__c | Order Id | Text(18) | Yes | Salesforce record ID of the Order__c |
| Status__c | Status | Text(255) | Yes | Order status at time of event |

---

### Case (Standard Object — Custom Fields Only)

#### Custom Fields

| API Name | Label | Type | Notes |
|----------|-------|------|-------|
| Case_Category__c | Case Category | Picklist | Mechanical, Electrical, Electronic, Structural, Other. Restricted. |
| Product__c | Product | Lookup → Product__c | SetNull on product delete; used to link case to specific bike |

---

## Relationships Summary

### Master-Detail

| Parent | Child | Relationship Name | Cascade Delete |
|--------|-------|-------------------|---------------|
| Order__c | Order_Item__c | Order_Items | Yes |

### Lookups

| From Object | Field | To Object | Required | On Delete |
|-------------|-------|-----------|----------|-----------|
| Order__c | Account__c | Account | Yes | Restrict |
| Product__c | Product_Family__c | Product_Family__c | No | SetNull |
| Order_Item__c | Product__c | Product__c | No | SetNull |
| Case | Product__c | Product__c | No | SetNull |

### Junction Objects (Many-to-Many)
None identified.

---

## Automation Summary

### Triggers
None in source control.

### Platform Events
| Event | Publish Behavior | Publisher | Consumer |
|-------|-----------------|-----------|---------|
| Manufacturing_Event__e | PublishAfterCommit | orderBuilder LWC (on order submission) | External manufacturing system |

### Change Data Capture
| Channel Member | Object |
|----------------|--------|
| ChangeEvents_Order_ChangeEvent | Order__c |

### Flows
None in source control (UI-built flows not captured in this repo).

---

## Key Apex Classes

| Class | Scope | Purpose |
|-------|-------|---------|
| ProductController | with sharing | `getProducts(filters, pageNumber)` — paginated, filterable product query (global cacheable); `getSimilarProducts(productId, familyId)` — same-family products |
| OrderController | with sharing | `getOrderItems(orderId)` — retrieves order line items with product details |
| ProductRecordInfoController | — | Additional product detail data for record page |
| PagedResult | — | Wrapper: `pageSize`, `pageNumber`, `totalItemCount`, `records` |
| HeroDetailsPositionCustomPicklist | — | Custom metadata picklist for hero component positioning |
| CommunitiesLandingController | — | Experience Cloud community landing page |

---

*Generated: 2026-06-24*
*Source: force-app/main/default/objects/ (all .object-meta.xml and .field-meta.xml files), force-app/main/default/classes/*

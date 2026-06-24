---
paths: ["**/*.cls", "**/*.trigger", "**/*.flow-meta.xml"]
---

# Architecture & Patterns

## Overview

E-Bikes LWC uses a **thin, flat Apex architecture** — no layering, no frameworks, no triggers. Controllers speak directly to the database. The interesting architecture lives in the **LWC layer**, which uses Lightning Message Service for pub/sub, UiRecordApi for direct DML from JavaScript, and the EMP API for real-time Platform Event subscriptions. The manufacturing integration is entirely event-driven via `Manufacturing_Event__e`.

---

## Trigger Framework

**None.** Zero trigger files exist in source control. No `TriggerHandler`, no TAF, no fflib domain layer.

**Impact for new code:** If a trigger is added to this project, there is no existing pattern to follow. Recommend establishing a convention before the first trigger is written.

---

## Service Layer

**None.** Controllers contain all business logic and SOQL. The call chain is:

```
LWC @wire / imperative call
    ↓
@AuraEnabled Controller method (direct SOQL + return)
    ↓
Salesforce Database
```

There is no `*Service.cls` or `*Selector.cls` abstraction layer.

---

## Folder Structure

```
force-app/main/default/
├── classes/                  # All Apex — flat, no sub-folders
│   ├── CommunitiesLandingController.cls
│   ├── HeroDetailsPositionCustomPicklist.cls
│   ├── OrderController.cls
│   ├── PagedResult.cls
│   ├── ProductController.cls
│   ├── ProductRecordInfoController.cls
│   ├── TestOrderController.cls         ← test
│   ├── TestProductController.cls       ← test
│   └── CommunitiesLandingControllerTest.cls  ← test
├── lwc/                      # 13 LWC components
│   ├── accountMap/           ← LDS getRecord + lightning-map
│   ├── createCase/           ← lightning-record-edit-form
│   ├── errorPanel/           ← shared error display utility
│   ├── hero/                 ← Experience Cloud hero banner (renderedCallback DOM)
│   ├── heroDetails/          ← Apex @wire + navigation
│   ├── ldsUtils/             ← shared JS utility (reduceErrors)
│   ├── orderBuilder/         ← UiRecordApi CRUD + drag/drop + EMP subscribe
│   ├── orderItemTile/        ← custom event upward communication
│   ├── orderStatusPath/      ← EMP API subscription + LDS getPicklistValues
│   ├── paginator/            ← pure presentation, custom events
│   ├── placeholder/          ← static resource logo display
│   ├── productCard/          ← LMS subscriber + NavigationMixin + LDS
│   ├── productFilter/        ← LMS publisher + getPicklistValues @wire
│   ├── productListItem/      ← NavigationMixin presentation
│   ├── productTile/          ← drag source, custom event publisher
│   ├── productTileList/      ← LMS subscriber + Apex @wire + pagination
│   └── similarProducts/      ← chained @wire (getRecord → getSimilarProducts)
├── objects/                  # 4 custom objects + 1 platform event + Case extensions
├── messageChannels/          # 2 LMS channels: ProductSelected, ProductsFiltered
├── flows/                    # None in source control
└── triggers/                 # None
```

---

## Naming Conventions (Observed)

| Type | Convention | Example |
|------|------------|---------|
| Controllers | `<Domain>Controller` | `ProductController`, `OrderController` |
| Test classes | Mixed: `Test<Class>` prefix OR `<Class>Test` suffix | `TestOrderController`, `CommunitiesLandingControllerTest` |
| DTO/Wrapper | Plain noun | `PagedResult` |
| Global Visual Editor | Descriptive noun | `HeroDetailsPositionCustomPicklist` |
| LWC components | camelCase (maps to kebab in HTML) | `orderBuilder` → `c-order-builder` |
| LMS channels | PascalCase + `__c` suffix | `ProductSelected__c`, `ProductsFiltered__c` |
| Custom events | lowercase single word or camelCase | `selected`, `orderitemchange`, `orderitemdelete` |
| Schema import aliases | camelCase `<FIELD>_FIELD` | `PRODUCT_MSRP_FIELD`, `ORDER_FIELD` |
| Message channels import | UPPER_SNAKE | `PRODUCT_SELECTED_MESSAGE`, `PRODUCTS_FILTERED_MESSAGE` |

---

## Dynamic SOQL Pattern

`ProductController` demonstrates the project's only dynamic query. Pattern: build `criteria` array, `String.join` with ` AND `, prefix with `WHERE`. All values via bind variables — no raw string concatenation of user data.

```apex
String[] criteria = new List<String>{};
if (!String.isEmpty(filters.searchKey)) {
    key = '%' + filters.searchKey + '%';
    criteria.add('Name LIKE :key');
}
if (filters.maxPrice >= 0) {
    criteria.add('MSRP__c <= :maxPrice');
}
if (criteria.size() > 0) {
    whereClause = 'WHERE ' + String.join(criteria, ' AND ');
}
result.records = Database.query(
    'SELECT Id, Name FROM Product__c ' + whereClause + ' WITH USER_MODE ORDER BY Name LIMIT :pageSize OFFSET :offset'
);
```

---

## LWC Architecture Patterns

### Pattern 1: LMS Pub/Sub (decoupled cross-component)

Used between `productFilter` (publisher), `productTileList` (subscriber), and `productCard` (subscriber). Components on the same page communicate without parent/child relationship.

```
productFilter ──publish(ProductsFiltered)──► productTileList
productTile   ──publish(ProductSelected)──► productCard
```

Channels defined in `force-app/main/default/messageChannels/`.

### Pattern 2: UiRecordApi DML from JS (orderBuilder)

`orderBuilder` creates, updates, and deletes `Order_Item__c` records directly from JavaScript using `createRecord`, `updateRecord`, `deleteRecord` from `lightning/uiRecordApi`. No Apex controller involved in DML. Optimistic UI updates on client before server confirmation, with rollback on error.

```javascript
import { createRecord, updateRecord, deleteRecord } from 'lightning/uiRecordApi';

createRecord(recordInput)
    .then(() => refreshApex(this.wiredOrderItems))
    .catch((e) => this.dispatchEvent(new ShowToastEvent({ variant: 'error', ... })));
```

### Pattern 3: EMP API Streaming (orderStatusPath)

`orderStatusPath` subscribes to `Manufacturing_Event__e` via `lightning/empApi` in `connectedCallback` and unsubscribes in `disconnectedCallback`. Used to update the order status path UI in real-time when manufacturing sends events.

```javascript
import { subscribe, unsubscribe, onError, isEmpEnabled } from 'lightning/empApi';
const MANUFACTURING_EVENT_CHANNEL = '/event/Manufacturing_Event__e';

async connectedCallback() {
    const isEmpApiEnabled = await isEmpEnabled();
    this.subscription = await subscribe(MANUFACTURING_EVENT_CHANNEL, -1, (event) => {
        if (event.data.payload.Order_Id__c === this.recordId) {
            this.setPicklistValue(event.data.payload.Status__c);
        }
    });
}
disconnectedCallback() {
    if (this.subscription) unsubscribe(this.subscription);
}
```

### Pattern 4: Chained @wire (similarProducts)

`similarProducts` uses the output of one `@wire` as the input to another. First wire fetches the `Product_Family__c` field value; that value reactively drives the second wire for similar product query.

```javascript
@wire(getRecord, { recordId: '$recordId', fields })
product;

@wire(getSimilarProducts, {
    productId: '$recordId',
    familyId: '$product.data.fields.Product_Family__c.value'
})
similarProducts;
```

### Pattern 5: Drag and Drop (orderBuilder + productTile)

`productTile` sets drag data as JSON in `dragstart`. `orderBuilder` reads it on `drop` and creates a record.

```javascript
// productTile — drag source
handleDragStart(event) {
    event.dataTransfer.setData('product', JSON.stringify(this.product));
}

// orderBuilder — drop target
handleDrop(event) {
    const product = JSON.parse(event.dataTransfer.getData('product'));
    createRecord({ apiName: ORDER_ITEM_OBJECT.objectApiName, fields: { ... } });
}
```

---

## DML & Security

| Aspect | Pattern |
|--------|---------|
| Apex DML | Not used in production Apex (no insert/update/delete) |
| LWC DML | `createRecord`, `updateRecord`, `deleteRecord` from `lightning/uiRecordApi` in `orderBuilder` |
| SOQL FLS | `WITH USER_MODE` on every query |
| Sharing | `with sharing` on all Apex classes |
| Schema integrity | `@salesforce/schema/` imports in LWC for object/field API names |

---

## Flows Architecture

**None in source control.** No `.flow-meta.xml` files present. All UI-created flows, if any exist in the org, are not tracked in this repo.

---

## Anti-Patterns to Be Aware Of

| Issue | Where | Detail |
|-------|-------|--------|
| No error handling in Apex | All controllers | Exceptions propagate unhandled; LWC catches them via wire `.error` or `.catch` |
| Hardcoded record type ID | `productFilter.js` | `recordTypeId: '012000000000000AAA'` (generic default) passed to `getPicklistValues` |
| No bulk safeguards | `ProductController` | Page size fixed at 9; offset-based pagination (not keyset) — may degrade at very large datasets |
| `SeeAllData=true` in one test | `CommunitiesLandingControllerTest` | Couples test to org data |
| Mixed test naming | `classes/` | Both `Test<Class>` and `<Class>Test` naming conventions present |

---

*Generated: 2026-06-24*
*Source: force-app/main/default/classes/, force-app/main/default/lwc/*

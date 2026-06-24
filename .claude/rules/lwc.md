---
paths: ["**/lwc/**/*.js", "**/lwc/**/*.html", "**/lwc/**/*.css"]
---

# LWC Structure

> How Lightning Web Components are built in this project.

## Component Inventory

| Metric | Value |
|--------|-------|
| Total components | 13 (+ 1 utility module: `ldsUtils`) |
| Components with Jest tests | 13 |
| Components without tests | `createCase`, `orderItemTile`, `productCard` |
| Packages | Single: `force-app` |
| API Version | 62.0 (from meta.xml files) |

### Component Distribution

| Type | Count | Components |
|------|-------|-----------|
| Container / Smart | 4 | `productTileList`, `orderBuilder`, `productCard`, `orderStatusPath` |
| Presentation / Dumb | 5 | `productTile`, `productListItem`, `orderItemTile`, `paginator`, `placeholder` |
| Form / Data-entry | 2 | `createCase`, `productFilter` |
| Display / Detail | 2 | `accountMap`, `heroDetails` |
| Experience Cloud | 2 | `hero`, `heroDetails` |
| Utility module (no UI) | 1 | `ldsUtils` |

---

## File Structure (Observed)

### Standard Component (all components follow this)
```
componentName/
├── componentName.js
├── componentName.html
├── componentName.css          (11 of 13 have CSS)
├── componentName.js-meta.xml
└── __tests__/
    ├── componentName.test.js
    └── data/                  (mock JSON data for wire adapters)
```

### Utility Module (ldsUtils — no HTML/CSS)
```
ldsUtils/
├── ldsUtils.js                (exported function only, no default class)
└── ldsUtils.js-meta.xml
```

### errorPanel (multi-template component)
```
errorPanel/
├── errorPanel.js
├── errorPanel.html            (unused default)
├── errorPanel.js-meta.xml
└── templates/
    ├── noDataIllustration.html
    └── inlineMessage.html
```
Uses `render()` method to switch templates based on `type` prop.

---

## Data Source Approach

| Pattern | Count | Components |
|---------|-------|-----------|
| `@wire` Apex | 5 | `productTileList`, `orderBuilder`, `heroDetails`, `similarProducts`, `orderStatusPath` (picklist) |
| `@wire` LDS (`getRecord`) | 3 | `accountMap`, `similarProducts`, `orderStatusPath` |
| `@wire` UIObjectInfo (`getPicklistValues`, `getObjectInfo`) | 2 | `productFilter`, `orderStatusPath` |
| `@wire` LMS (`MessageContext`) | 3 | `productFilter`, `productCard`, `productTileList` |
| UiRecordApi imperative DML | 1 | `orderBuilder` (`createRecord`, `updateRecord`, `deleteRecord`) |
| `refreshApex` | 1 | `orderBuilder` (after createRecord) |
| `lightning-record-edit-form` | 1 | `createCase` |
| `lightning-record-view-form` | 1 | `productCard` |
| Static Resource URL | 2 | `hero`, `placeholder` |

### Wire Apex Example (`productTileList.js`)
```javascript
import getProducts from '@salesforce/apex/ProductController.getProducts';

@wire(getProducts, { filters: '$filters', pageNumber: '$pageNumber' })
products;
// Used in template as products.data and products.error
```

### Wire LDS Example (`accountMap.js`)
```javascript
import { getRecord, getFieldValue } from 'lightning/uiRecordApi';
import BILLING_STREET from '@salesforce/schema/Account.BillingStreet';

@wire(getRecord, { recordId: '$recordId', fields })
wiredRecord({ error, data }) {
    if (data) {
        this.markers = [{ location: { Street: getFieldValue(data, BILLING_STREET) } }];
    } else if (error) {
        this.error = error;
    }
}
```

### Chained Wire Example (`similarProducts.js`)
```javascript
// First wire fetches Product_Family__c field
@wire(getRecord, { recordId: '$recordId', fields: [PRODUCT_FAMILY_FIELD] })
product;

// Second wire uses output of first wire reactively
@wire(getSimilarProducts, {
    productId: '$recordId',
    familyId: '$product.data.fields.Product_Family__c.value'
})
similarProducts;
```

### Imperative DML Example (`orderBuilder.js`)
```javascript
import { createRecord } from 'lightning/uiRecordApi';
import { refreshApex } from '@salesforce/apex';

createRecord({ apiName: ORDER_ITEM_OBJECT.objectApiName, fields })
    .then(() => refreshApex(this.wiredOrderItems))
    .catch((e) => this.dispatchEvent(new ShowToastEvent({
        title: 'Error creating order',
        message: reduceErrors(e).join(', '),
        variant: 'error'
    })));
```

---

## Communication Patterns

### Summary

| Pattern | Direction | Used by |
|---------|-----------|---------|
| `@api` property | Parent → Child | All presentation components |
| Custom Event | Child → Parent | `productTile`, `orderItemTile`, `paginator` |
| LMS publish | Component → Any | `productFilter`, `productTileList` |
| LMS subscribe | Any → Component | `productTileList`, `productCard` |
| EMP API | Platform Event → Component | `orderStatusPath` |

### Custom Event Naming Convention
- Single-word lowercase: `selected`, `previous`, `next`, `refresh`
- Compound camelCase (no hyphens): `orderitemchange`, `orderitemdelete`
- No `bubbles: true` or `composed: true` — all events stay within component tree

### Custom Event Example (`orderItemTile.js` → `orderBuilder.js`)
```javascript
// CHILD — orderItemTile.js fires event with data
saveOrderItem() {
    const event = new CustomEvent('orderitemchange', {
        detail: Object.assign({}, { Id: this.orderItem.Id }, this.form)
    });
    this.dispatchEvent(event);
}
```

```html
<!-- PARENT — orderBuilder.html listens -->
<c-order-item-tile
    key={orderItem.Id}
    order-item={orderItem}
    onorderitemchange={handleOrderItemChange}
    onorderitemdelete={handleOrderItemDelete}
></c-order-item-tile>
```

### LMS Example (`productFilter.js` publishes, `productTileList.js` subscribes)
```javascript
// Publisher — productFilter.js
import { publish, MessageContext } from 'lightning/messageService';
import PRODUCTS_FILTERED_MESSAGE from '@salesforce/messageChannel/ProductsFiltered__c';

@wire(MessageContext) messageContext;

publish(this.messageContext, PRODUCTS_FILTERED_MESSAGE, { filters: this.filters });

// Subscriber — productTileList.js
import { subscribe, MessageContext } from 'lightning/messageService';

connectedCallback() {
    this.productFilterSubscription = subscribe(
        this.messageContext, PRODUCTS_FILTERED_MESSAGE,
        (message) => this.handleFilterChange(message)
    );
}
handleFilterChange(message) {
    this.filters = { ...message.filters };
    this.pageNumber = 1;
}
```

---

## Template Patterns

### Conditional Rendering
**Syntax used:** Modern `lwc:if` / `lwc:else` / `lwc:elseif` — consistently used across all components. No legacy `if:true` present.

```html
<!-- accountMap.html -->
<template lwc:if={markers.length}>
    <lightning-map map-markers={markers}></lightning-map>
</template>
<template lwc:else>
    <c-error-panel friendly-message="No address to map"></c-error-panel>
</template>
```

### Iteration Pattern
**Syntax used:** `for:each` with `key` on the iterated element. (Note: `for:each` is the stable iteration directive; `lwc:for` was not observed.)

```html
<!-- productTileList.html -->
<template for:each={products.data.records} for:item="product">
    <c-product-tile
        key={product.Id}
        product={product}
        draggable={tilesAreDraggable}
        onselected={handleProductSelected}
    ></c-product-tile>
</template>
```

### Dynamic Classes
**Approach:** JavaScript getter that returns a CSS class string. Used in `orderStatusPath` and `hero`.

```javascript
// orderStatusPath.js
getPathItemCssClasses(isCurrent, isCompleted) {
    let cssClasses = 'slds-path__item';
    if (isCurrent) cssClasses += ' slds-is-current slds-is-active';
    if (!isCurrent && isCompleted) cssClasses += ' slds-is-complete';
    else cssClasses += ' slds-is-incomplete';
    return cssClasses;
}
```

### Schema Import Pattern
Fields referenced via `@salesforce/schema/` imports, not string literals. Ensures compile-time referential integrity.

```javascript
import NAME_FIELD from '@salesforce/schema/Product__c.Name';
import MSRP_FIELD from '@salesforce/schema/Product__c.MSRP__c';
// Used as:  field-name={msrpField}  in template
```

**Exception:** `orderItemTile` uses direct field access (`orderItem.Price__c`) instead of schema imports — the comment in the file explicitly notes this trade-off.

---

## State Management

| Pattern | Usage |
|---------|-------|
| `@track` | Not used — all class fields are reactive by default (post-Spring '20) |
| Computed properties (getters) | Common — `hasNoOrderItems`, `isNotFirstPage`, `totalPages`, `currentPageNumber`, `errorMessages` |
| Wire stored for `refreshApex` | `wiredOrderItems` in `orderBuilder` stores wire result object |
| Optimistic UI | `orderBuilder` — client updates before server confirm; rollback in `.catch` |

### Getter Example (`paginator.js`)
```javascript
get totalPages() {
    return Math.ceil(this.totalItemCount / this.pageSize);
}
get isNotFirstPage() {
    return this.pageNumber !== 1;
}
```

### api getter/setter Pattern (`productTile.js`)
Used to extract fields from the `@api product` object on assignment:

```javascript
_product;
@api
get product() { return this._product; }
set product(value) {
    this._product = value;
    this.pictureUrl = value.Picture_URL__c;
    this.name = value.Name;
    this.msrp = value.MSRP__c;
}
```

---

## Lifecycle Hooks Usage

| Hook | Component | Used for |
|------|-----------|----------|
| `connectedCallback` | `orderStatusPath` | EMP API setup, `isEmpEnabled()` check, subscribe to `Manufacturing_Event__e` |
| `connectedCallback` | `productTileList` | Subscribe to `ProductsFiltered` LMS message |
| `connectedCallback` | `productCard` | Subscribe to `ProductSelected` LMS message |
| `renderedCallback` | `hero` | DOM query to set `overlay.style.opacity` from `@api opacity` prop |
| `disconnectedCallback` | `orderStatusPath` | `unsubscribe(this.subscription)` — EMP cleanup |
| `render()` | `errorPanel` | Template switch: `noDataIllustration.html` vs `inlineMessage.html` based on `type` prop |

---

## Styling Approach

| Aspect | Finding |
|--------|---------|
| Primary framework | SLDS exclusively — `slds-*` classes throughout |
| Custom CSS | 11 of 13 components have a `.css` file for layout/spacing tweaks |
| CSS variables | Not observed |
| `:host` scoping | Not explicitly used |
| Inline styles | `hero.js` sets `overlay.style.opacity` via `renderedCallback` (one-off) |

---

## Error Handling

| Pattern | Usage |
|---------|-------|
| `c-error-panel` component | Standard error display for wire `.error` results (`accountMap`, `productTileList`, `similarProducts`, `productFilter`, `orderBuilder`) |
| `ShowToastEvent` | DML failures in `orderBuilder` (error variant); success in `createCase` |
| `errorPanel.type = 'inlineMessage'` | Inline text error (used in `productFilter` for picklist load failures) |
| `ldsUtils.reduceErrors()` | Normalizes LDS/Apex/network errors into `String[]` for display |
| No try/catch in Apex | Exceptions propagate to LWC `.error` property or `.catch` handler |

### Error Display Example (`orderBuilder.js`)
```javascript
import { reduceErrors } from 'c/ldsUtils';
import { ShowToastEvent } from 'lightning/platformShowToastEvent';

.catch((e) => {
    this.dispatchEvent(new ShowToastEvent({
        title: 'Error creating order',
        message: reduceErrors(e).join(', '),
        variant: 'error'
    }));
});
```

---

## Debounce Pattern (`productFilter.js`)

Used to prevent excessive Apex calls while user types in search/slider:

```javascript
const DELAY = 350;

delayedFireFilterChangeEvent() {
    window.clearTimeout(this.delayTimeout);
    this.delayTimeout = setTimeout(() => {
        publish(this.messageContext, PRODUCTS_FILTERED_MESSAGE, { filters: this.filters });
    }, DELAY);
}
```

---

## NavigationMixin Pattern

Used by `productCard` and `productListItem` to navigate to record pages:

```javascript
import { NavigationMixin } from 'lightning/navigation';

export default class ProductListItem extends NavigationMixin(LightningElement) {
    handleViewDetailsClick() {
        this[NavigationMixin.Navigate]({
            type: 'standard__recordPage',
            attributes: {
                recordId: this.product.Id,
                objectApiName: PRODUCT_OBJECT.objectApiName,
                actionName: 'view'
            }
        });
    }
}
```

---

## meta.xml Targets Observed

| Target | Components |
|--------|-----------|
| `lightning__RecordPage` | `accountMap`, `orderBuilder`, `orderStatusPath`, `productCard`, `productTileList`, `similarProducts` |
| `lightning__AppPage` | `orderBuilder`, `productCard`, `productFilter`, `productTileList` |
| `lightning__HomePage` | `orderBuilder`, `productCard`, `productFilter`, `productTileList` |
| `lightningCommunity__Page` | `createCase`, `hero`, `orderBuilder`, `productCard`, `productFilter`, `productTileList`, `similarProducts` |
| `lightningCommunity__Default` | `hero`, `orderBuilder`, `productTileList`, `similarProducts` |
| No target | `errorPanel`, `heroDetails`, `ldsUtils`, `orderItemTile`, `paginator`, `placeholder`, `productListItem`, `productTile` |

---

*Analyzed from: 13 LWC components + 1 utility module*
*Generated: 2026-06-24*
*Source: force-app/main/default/lwc/*

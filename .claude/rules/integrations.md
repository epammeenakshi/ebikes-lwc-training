---
paths: ["**/platformEventChannels/**", "**/messageChannels/**", "**/cspTrustedSites/**", "**/platformEventChannelMembers/**", "**/lwc/orderStatusPath/**"]
---

# Integrations & Event Architecture

> All external integrations, event-driven communication, and platform channels in E-Bikes LWC.

---

## Integration Summary

| Type | Present | Details |
|------|---------|---------|
| HTTP callouts (Named Credentials) | None | No `HttpRequest`/`HttpResponse` in any Apex class |
| External Service Registrations | None | No `.externalServiceRegistration-meta.xml` |
| Named Credentials | None | No Named Credential metadata in source control |
| Platform Events | 1 | `Manufacturing_Event__e` |
| LMS Channels | 2 | `ProductSelected__c`, `ProductsFiltered__c` |
| CDC (Change Data Capture) | 1 | `Order__ChangeEvent` |
| CSP Trusted Sites | 1 | Amazon S3 (product images) |
| EMP API (streaming) | 1 component | `orderStatusPath` subscribes to `Manufacturing_Event__e` |

---

## Platform Event: `Manufacturing_Event__e`

The only external-facing event channel. Used to communicate manufacturing status updates back to the order UI in real-time.

### Metadata
- **API Name**: `Manufacturing_Event__e`
- **Type**: Platform Event
- **Publish Behavior**: `PublishAfterCommit`
- **Delivery Mode**: `HighVolume`

### Fields

| Field | Type | Length | Required | Description |
|-------|------|--------|----------|-------------|
| `Order_Id__c` | Text | 18 | Yes | Salesforce record ID of the order |
| `Status__c` | Text | 255 | Yes | New manufacturing status value |

### Flow

```
Manufacturing System
      │
      │  publishes Manufacturing_Event__e
      │  { Order_Id__c: <id>, Status__c: <status> }
      ▼
Salesforce Platform Event Bus
      │
      │  EMP API streaming (/event/Manufacturing_Event__e)
      ▼
orderStatusPath LWC (connectedCallback subscriber)
      │
      │  if event.Order_Id__c === this.recordId
      │       → setPicklistValue(event.Status__c)
      ▼
UI path indicator updates in real-time
```

### Publisher
`orderBuilder` LWC and `orderStatusPath` LWC both interact with manufacturing status — but publishing from Salesforce to an external system is out of scope for this sample app. The event is designed to be received **from** manufacturing.

### Subscriber (`orderStatusPath.js`)
```javascript
import { subscribe, unsubscribe, onError, isEmpEnabled } from 'lightning/empApi';
const MANUFACTURING_EVENT_CHANNEL = '/event/Manufacturing_Event__e';

async connectedCallback() {
    const isEmpApiEnabled = await isEmpEnabled();
    if (!isEmpApiEnabled) return;
    onError((error) => console.error('EMP API error: ', JSON.stringify(error)));
    this.subscription = await subscribe(
        MANUFACTURING_EVENT_CHANNEL,
        -1,      // replay: -1 = new events only
        (event) => {
            if (event.data.payload.Order_Id__c === this.recordId) {
                this.setPicklistValue(event.data.payload.Status__c);
            }
        }
    );
}

disconnectedCallback() {
    if (this.subscription) unsubscribe(this.subscription);
}
```

**Key details:**
- Replay ID `-1` = new events only (not replaying from event bus history)
- Filters by `Order_Id__c === this.recordId` — component is record-page scoped
- Gracefully degrades if EMP API not available (`isEmpEnabled()` check)
- Cleans up subscription in `disconnectedCallback` to prevent memory leaks

---

## LMS Channels (Lightning Message Service)

Internal pub/sub between unrelated LWC components on the same page. No external system involved.

### `ProductsFiltered__c`

| Property | Value |
|----------|-------|
| API Name | `ProductsFiltered__c` |
| Field | `filters` (Text) — "Current product filters" |
| Publisher | `productFilter` LWC |
| Subscriber | `productTileList` LWC |
| Purpose | Communicate active filter state when user changes search/price/category |

```javascript
// productFilter.js — publisher
import { publish, MessageContext } from 'lightning/messageService';
import PRODUCTS_FILTERED_MESSAGE from '@salesforce/messageChannel/ProductsFiltered__c';

publish(this.messageContext, PRODUCTS_FILTERED_MESSAGE, { filters: this.filters });
```

```javascript
// productTileList.js — subscriber
import { subscribe, MessageContext } from 'lightning/messageService';

connectedCallback() {
    this.subscription = subscribe(
        this.messageContext, PRODUCTS_FILTERED_MESSAGE,
        (message) => {
            this.filters = { ...message.filters };
            this.pageNumber = 1;
        }
    );
}
```

### `ProductSelected__c`

| Property | Value |
|----------|-------|
| API Name | `ProductSelected__c` |
| Field | `productId` (Text) — "Selected product Id" |
| Publisher | `productTileList` LWC (when tile clicked) |
| Subscriber | `productCard` LWC |
| Purpose | Drive product detail card display when user clicks a product tile |

```javascript
// productTileList.js — publishes when tile is selected
publish(this.messageContext, PRODUCT_SELECTED_MESSAGE, { productId: product.Id });

// productCard.js — subscribes to show selected product details
this.subscription = subscribe(
    this.messageContext, PRODUCT_SELECTED_MESSAGE,
    (message) => { this.recordId = message.productId; }
);
```

---

## Change Data Capture: `Order__ChangeEvent`

| Property | Value |
|----------|-------|
| Channel | `ChangeEvents_Order_ChangeEvent` |
| Member | `Order__ChangeEvent` |
| Object | `Order__c` (custom object) |

A CDC subscription is configured in source control (`platformEventChannelMembers/`) to stream `Order__c` record changes. **No LWC component currently subscribes to this channel** — the CDC subscription exists in metadata but is not yet wired to any component or trigger. This is available infrastructure for future real-time order update features.

---

## CSP Trusted Site: Amazon S3

| Property | Value |
|----------|-------|
| API Name | `s3_us_west_2_amazonaws_com` |
| Endpoint | `https://s3-us-west-2.amazonaws.com` |
| Context | All |
| `isApplicableToImgSrc` | `true` |
| `isApplicableToMediaSrc` | `true` |

**Purpose:** Sample product bike images are hosted on Amazon S3. The CSP trusted site allows the browser to load `<img>` and `<video/audio>` from this origin without Content Security Policy violations.

**Impact:** If `Picture_URL__c` values on `Product__c` records point to this S3 bucket, removing this CSP entry will break product image display across `productTile`, `productCard`, and `productListItem`.

---

## No HTTP Callouts

There are zero HTTP callouts in this project:
- No `HttpRequest` / `HttpResponse` usage in any Apex class
- No `Callable` implementations for external systems
- No `ExternalService` registrations
- No `NamedCredential` metadata

All external communication is inbound-only via Platform Events (manufacturing system pushes to Salesforce event bus). Salesforce does not call out to any external system.

---

## Integration Architecture Diagram

```
External Manufacturing System
        │
        │ publishes
        ▼
Manufacturing_Event__e (HighVolume, PublishAfterCommit)
        │
        │ EMP API streaming subscription
        ▼
orderStatusPath LWC ──────────────────────────────► Status path UI update

Amazon S3 (s3-us-west-2.amazonaws.com)
        │
        │ img/media src (CSP trusted)
        ▼
Product images in productTile / productCard / productListItem

                    ┌─────────────────────────┐
                    │   LMS (internal only)   │
                    │                         │
productFilter ─────publish(ProductsFiltered)──► productTileList
productTileList ───publish(ProductSelected)───► productCard
                    └─────────────────────────┘

Order__c changes ──► ChangeEvents_Order_ChangeEvent (CDC, not yet consumed)
```

---

*Generated: 2026-06-24*
*Source: force-app/main/default/platformEventChannels/, messageChannels/, cspTrustedSites/, platformEventChannelMembers/, lwc/orderStatusPath/*

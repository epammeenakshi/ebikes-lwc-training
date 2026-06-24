---
paths: ["**/*Test.cls", "**/test_*.cls", "**/*.test.js"]
---

# Testing Patterns

> Testing conventions observed in this project. Both Apex and LWC Jest covered.

---

## Apex Testing

### File Naming
- **Convention used**: Mixed — both `Test<ClassName>` prefix AND `<ClassName>Test` suffix are present
  - `TestOrderController.cls` — prefix style
  - `TestProductController.cls` — prefix style
  - `CommunitiesLandingControllerTest.cls` — suffix style
- **Location**: Flat `classes/` directory alongside production classes (no `tests/` sub-folder)
- **Annotation**: `@isTest` on class, `@testSetup` on setup method, `@IsTest` on individual methods

### Test Class Structure

```apex
@isTest
public class TestOrderController {

    @testSetup
    static void setup() {
        Account acc = new Account(Name = 'Sample Account');
        insert acc;

        Order__c order = new Order__c(Account__c = acc.Id);
        insert order;

        Product__c p = new Product__c(Name = 'Sample Product');
        insert p;

        Order_Item__c orderItem = new Order_Item__c(
            Order__c = order.Id,
            Product__c = p.Id
        );
        insert orderItem;
    }

    @isTest
    static void testGetOrderItems() {
        Order__c testOrder = [SELECT Id FROM Order__c];
        List<Order_Item__c> orderItems = OrderController.getOrderItems(testOrder.Id);
        Assert.areEqual(1, orderItems.size());
    }
}
```

**Observations:**
- `@testSetup` used in both `TestOrderController` and `TestProductController` — standard approach
- Test data created inline, no separate `TestDataFactory` class
- Test method names: `testGetOrderItems()`, `getProducts_works()`, `getSimilarProducts_works()` — inconsistent naming styles
- No `Test.startTest()` / `Test.stopTest()` wrappers used (no async or governor limit concerns in current tests)

### Test Setup Pattern

Both production test classes use `@testSetup` for data creation:

```apex
@testSetup
static void createProducts() {
    Product_Family__c family = new Product_Family__c(
        Name = 'TestFamily',
        Category__c = 'Mountain'
    );
    insert family;

    insert new List<Product__c>{
        new Product__c(
            Name = PRODUCT_NAME1,
            MSRP__c = 1000,
            Category__c = 'Mountain',
            Level__c = 'Beginner',
            Material__c = 'Carbon',
            Product_Family__c = family.Id
        ),
        new Product__c(
            Name = PRODUCT_NAME2,
            MSRP__c = 1200,
            Category__c = 'Mountain',
            Level__c = 'Racer',
            Material__c = 'Carbon',
            Product_Family__c = family.Id
        )
    };
}
```

**Pattern:** `insert new List<SObject>{ ... }` for bulk inserts within `@testSetup`.

### Assertion Style

**Uses the modern `Assert` class throughout** (not legacy `System.assertEquals`):

| Observed Usage | Example |
|----------------|---------|
| `Assert.areEqual(expected, actual)` | `Assert.areEqual(1, orderItems.size())` |
| `Assert.areEqual(expected, actual)` | `Assert.areEqual(PRODUCT_NAME1, ((Product__c)result.records[0]).Name)` |
| `Assert.isTrue(condition)` | `Assert.isTrue(String.isEmpty(url))` |

**Note:** No assertion messages used (two-argument form only). The skill rubric recommends adding messages — this project does not follow that practice.

### Private Constants for Test Data

```apex
private static final String PRODUCT_NAME1 = 'Sample Bike 1';
private static final String PRODUCT_NAME2 = 'Sample Bike 2';
```

Used in both `@testSetup` and test methods to avoid string duplication.

### Callout Mocking
**Not applicable** — no HTTP callouts exist in this project. No `HttpCalloutMock` implementations.

### SeeAllData Usage
- `CommunitiesLandingControllerTest` uses `@IsTest(SeeAllData=true)` — **noted as an exception** since `Network.communitiesLanding()` requires real org data.

### Bulk Testing
**Not present** — no tests with 200+ records. Current tests work with 1-2 records. If bulk triggers are added, bulk tests must be introduced.

---

## LWC Jest Testing

### Test Runner Setup
- Framework: `@salesforce/sfdx-lwc-jest`
- Import: `import { createElement } from '@lwc/engine-dom'` (not `'lwc'`)
- Wire adapter creation: `createApexTestWireAdapter` from `@salesforce/sfdx-lwc-jest`

### Test File Location
```
lwc/componentName/__tests__/componentName.test.js
lwc/componentName/__tests__/data/           ← mock JSON files
    getOrderItems.json
    getOrderItemsEmpty.json
    getPicklistValues.json
```

### Standard Jest Test Structure

```javascript
import { createElement } from '@lwc/engine-dom';
import OrderBuilder from 'c/orderBuilder';
import getOrderItems from '@salesforce/apex/OrderController.getOrderItems';

// Mock the Apex wire adapter
jest.mock(
    '@salesforce/apex/OrderController.getOrderItems',
    () => {
        const { createApexTestWireAdapter } = require('@salesforce/sfdx-lwc-jest');
        return { default: createApexTestWireAdapter(jest.fn()) };
    },
    { virtual: true }
);

describe('c-order-builder', () => {
    afterEach(() => {
        // Reset DOM between tests (shared jsdom instance)
        while (document.body.firstChild) {
            document.body.removeChild(document.body.firstChild);
        }
    });

    async function flushPromises() {
        return Promise.resolve();
    }

    it('displays the correct number of tiles', async () => {
        const element = createElement('c-order-builder', { is: OrderBuilder });
        element.recordId = '0031700000pHcf8AAC';
        document.body.appendChild(element);

        // Emit wire data
        getOrderItems.emit(mockGetOrderItems);
        await flushPromises();

        const tiles = element.shadowRoot.querySelectorAll('c-order-item-tile');
        expect(tiles.length).toBe(mockGetOrderItems.length);
    });
});
```

### Wire Adapter Mocking Patterns

| Adapter | Pattern |
|---------|---------|
| Apex `@wire` | `createApexTestWireAdapter` — supports `.emit(data)` and `.error(err)` |
| LDS `getPicklistValues` | Standard wire mock from `@salesforce/sfdx-lwc-jest` — supports `.emit()` |
| LMS `publish` | Auto-mocked by `@salesforce/sfdx-lwc-jest`; `expect(publish).toHaveBeenCalledWith(...)` |

### Emitting Wire Data
```javascript
// Emit success
getOrderItems.emit(mockGetOrderItems);        // from JSON file

// Emit error
getOrderItems.error(mockError);              // e.g. { message: 'mockError' }
```

### Async DOM Update Pattern
```javascript
// After emitting wire data, flush microtask queue:
await flushPromises();  // defined as: async function flushPromises() { return Promise.resolve(); }

// For components using setTimeout (debounce):
jest.useFakeTimers();    // in beforeEach
jest.runAllTimers();     // after triggering the debounced action
```

### Accessibility Testing
Used in `orderBuilder.test.js` — every render state tested for accessibility:

```javascript
it('is accessible when orders returned', async () => {
    const element = createElement('c-order-builder', { is: OrderBuilder });
    document.body.appendChild(element);
    getOrderItems.emit(mockGetOrderItems);
    await flushPromises();
    await expect(element).toBeAccessible();
});
```

All three states tested: data returned, empty, error.

### LMS Testing Pattern (`productFilter.test.js`)
```javascript
import { publish } from 'lightning/messageService';
import PRODUCTS_FILTERED_MESSAGE from '@salesforce/messageChannel/ProductsFiltered__c';

// Verify LMS publish was called with correct message
expect(publish).toHaveBeenCalledWith(
    undefined,    // messageContext (undefined in test)
    PRODUCTS_FILTERED_MESSAGE,
    expect.objectContaining({
        filters: {
            maxPrice: expectedPrice,
            searchKey: expect.any(String)
        }
    })
);
```

### Mock JSON Data Files
Stored in `__tests__/data/`. Each file is a realistic snapshot of the API response:
- `getOrderItems.json` — array of `Order_Item__c` records with related `Product__r` fields
- `getOrderItemsEmpty.json` — empty array `[]`
- `getPicklistValues.json` — UI API picklist values structure

---

## Coverage Summary

| Component | Apex Test | LWC Jest |
|-----------|-----------|---------|
| `ProductController` | `TestProductController` | Via `productTileList.test.js` |
| `OrderController` | `TestOrderController` | Via `orderBuilder.test.js` |
| `ProductRecordInfoController` | None | Via `heroDetails.test.js` |
| `CommunitiesLandingController` | `CommunitiesLandingControllerTest` | N/A |
| `orderBuilder` | N/A | `orderBuilder.test.js` (8 cases + accessibility) |
| `productFilter` | N/A | `productFilter.test.js` (6+ cases) |
| `productTileList` | N/A | `productTileList.test.js` |
| `orderItemTile` | N/A | No tests |
| `productCard` | N/A | No tests |

---

## Common Test Failures & Fixes

| Failure | Cause | Fix |
|---------|-------|-----|
| `REQUIRED_FIELD_MISSING` on `Order__c` insert | `Account__c` is required | Always insert an `Account` first in `@testSetup` |
| `FIELD_CUSTOM_VALIDATION_EXCEPTION` on `Order__c.Status__c` | Restricted picklist — only defined values accepted | Use exact values: `'Draft'`, `'Submitted to Manufacturing'`, etc. |
| Wire data not rendering | Async timing | Call `await flushPromises()` after `.emit()` |
| LMS `publish` not spied | Module not auto-mocked | `@salesforce/sfdx-lwc-jest` auto-mocks `lightning/messageService` |
| Timer not firing | `setTimeout` in `delayedFireFilterChangeEvent` | Use `jest.useFakeTimers()` + `jest.runAllTimers()` |

---

*Generated: 2026-06-24*
*Source: force-app/main/default/classes/ (Apex tests), force-app/main/default/lwc/*\/__tests__\/ (Jest tests)*

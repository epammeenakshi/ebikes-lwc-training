---
paths: ["**/*.cls", "**/*.trigger"]
---

# Apex Structure

> How Apex code is structured in this project. Analysis of actual classes only — no prescription.

## Project Structure

| Metric | Value |
|--------|-------|
| Total classes | 9 |
| Total triggers | 0 |
| Test classes | 3 |
| Folder structure | Flat — all classes in a single `classes/` directory, no sub-folders |

### Class Distribution

| Type | Count | Examples |
|------|-------|---------|
| Controllers (`@AuraEnabled`) | 4 | `ProductController`, `OrderController`, `ProductRecordInfoController`, `CommunitiesLandingController` |
| DTOs / Wrappers | 1 | `PagedResult` |
| Global / Visual Editor | 1 | `HeroDetailsPositionCustomPicklist` |
| Test classes | 3 | `TestProductController`, `TestOrderController`, `CommunitiesLandingControllerTest` |
| Services | 0 | — |
| Selectors | 0 | — |
| Triggers | 0 | — |
| Handlers | 0 | — |
| Batches / Queueables | 0 | — |

---

## Trigger Framework

**Framework used:** None — zero triggers in source control. All business logic is in `@AuraEnabled` controllers called directly by LWC components. No trigger handler pattern to follow.

---

## Naming Conventions (Observed)

### Classes

| Type | Convention | Examples |
|------|------------|---------|
| Controller | `<Domain>Controller` | `ProductController`, `OrderController`, `ProductRecordInfoController` |
| Test class | Inconsistent — both `Test<ClassName>` prefix AND `<ClassName>Test` suffix | `TestOrderController`, `TestProductController`, `CommunitiesLandingControllerTest` |
| DTO/Wrapper | Plain noun | `PagedResult` |
| Global utility | Plain descriptive noun | `HeroDetailsPositionCustomPicklist` |

### Variables & Methods

| Element | Convention | Examples |
|---------|------------|---------|
| Local variables | camelCase | `whereClause`, `pageSize`, `orderItems` |
| Constants (static final) | Not observed — only one static field, lowercase | `PAGE_SIZE` (static integer, not a constant) |
| Method names | camelCase verb phrases | `getProducts`, `getSimilarProducts`, `getOrderItems`, `getRecordInfo` |
| Inner class fields | camelCase with `{ get; set; }` | `searchKey`, `maxPrice`, `pageSize` |
| List types | `Type[]` array syntax preferred over `List<Type>` | `Product__c[]`, `String[]`, `Order_Item__c[]` |

---

## Controller Pattern

All controllers are `@AuraEnabled` entry points — no service layer exists. Controllers handle SOQL directly.

**Example from project** (`ProductController.cls`):
```apex
public with sharing class ProductController {
    static Integer PAGE_SIZE = 9;

    public class Filters {
        @AuraEnabled
        public String searchKey { get; set; }
        @AuraEnabled
        public Decimal maxPrice { get; set; }
        @AuraEnabled
        public String[] categories { get; set; }
    }

    @AuraEnabled(Cacheable=true scope='global')
    public static PagedResult getProducts(Filters filters, Integer pageNumber) {
        String key, whereClause = '';
        String[] criteria = new List<String>{};
        if (filters != null) {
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
        }
        Integer offset = (pageNumber - 1) * PAGE_SIZE;
        PagedResult result = new PagedResult();
        result.totalItemCount = Database.countQuery('SELECT count() FROM Product__c ' + whereClause);
        result.records = Database.query(
            'SELECT Id, Name, MSRP__c FROM Product__c ' + whereClause +
            ' WITH USER_MODE ORDER BY Name LIMIT :PAGE_SIZE OFFSET :offset'
        );
        return result;
    }
}
```

**Observations:**
- **Error handling**: None — no try/catch, no `AuraHandledException`. Exceptions propagate to the caller.
- **Return types**: Returns wrapper class (`PagedResult`) for paginated data; returns `SObject[]` or `List<SObject>` directly for simple queries.
- **Caching**: All methods use `@AuraEnabled(Cacheable=true)`. Methods exposed to Experience Cloud use `scope='global'`.
- **Inner classes**: Used for complex filter inputs (see `Filters` inner class in `ProductController`).
- **Dynamic SOQL pattern**: Criteria built as a `String[]`, joined with ` AND `, prefixed with `WHERE`. Bind variables used for all values (no concatenation of user input).

**Simple controller example** (`OrderController.cls`):
```apex
public with sharing class OrderController {
    @AuraEnabled(Cacheable=true)
    public static Order_Item__c[] getOrderItems(Id orderId) {
        return [
            SELECT Id, Qty_S__c, Qty_M__c, Qty_L__c, Price__c,
                   Product__r.Name, Product__r.MSRP__c, Product__r.Picture_URL__c
            FROM Order_Item__c
            WHERE Order__c = :orderId
            WITH USER_MODE
        ];
    }
}
```

---

## Service / Selector Pattern

**Not present.** This project has no service or selector layer. Controllers query directly with inline SOQL. There is no `*Service.cls` or `*Selector.cls` abstraction.

---

## DTO Pattern

`PagedResult.cls` is the only wrapper/DTO class. Used as the return type for paginated queries.

```apex
public with sharing class PagedResult {
    @AuraEnabled
    public Integer pageSize { get; set; }

    @AuraEnabled
    public Integer pageNumber { get; set; }

    @AuraEnabled
    public Integer totalItemCount { get; set; }

    @AuraEnabled
    public Object[] records { get; set; }
}
```

**Observations:**
- All properties decorated with `@AuraEnabled`
- `records` typed as `Object[]` to allow returning any sObject type

---

## Global / Visual Editor Pattern

`HeroDetailsPositionCustomPicklist.cls` provides a custom picklist for Lightning App Builder component properties.

```apex
global class HeroDetailsPositionCustomPicklist extends VisualEditor.DynamicPickList {
    global override VisualEditor.DataRow getDefaultValue() {
        return new VisualEditor.DataRow('Right', 'right');
    }
    global override VisualEditor.DynamicPickListRows getValues() {
        VisualEditor.DynamicPickListRows myValues = new VisualEditor.DynamicPickListRows();
        myValues.addRow(new VisualEditor.DataRow('Left', 'left'));
        myValues.addRow(new VisualEditor.DataRow('Right', 'right'));
        return myValues;
    }
}
```

---

## Async Patterns

**Not present.** No `@future`, `Batchable`, `Queueable`, or `Schedulable` classes exist.

---

## Exception Handling

**No custom exception classes.** No try/catch blocks in production Apex. Salesforce platform exceptions propagate unhandled to LWC, where `c-error-panel` and `ShowToastEvent` handle display.

---

## Security Patterns (Observed)

| Aspect | Usage in Project |
|--------|-----------------|
| Sharing keywords | `public with sharing` on all production classes; `global` on `HeroDetailsPositionCustomPicklist` |
| FLS enforcement | `WITH USER_MODE` on all SOQL queries (enforces FLS and CRUD) |
| Dynamic SOQL injection prevention | Bind variables only (`:key`, `:maxPrice`, `:categories`) — no raw string concat of user input |
| `SECURITY_ENFORCED` | Not used (superseded by `USER_MODE`) |
| `stripInaccessible` | Not used |

---

## ProductRecordInfoController Pattern

Used by `heroDetails` LWC to resolve a product/family name to a record ID + object type. Shows the "lookup by name, return [Id, ObjectType]" pattern:

```apex
@AuraEnabled(Cacheable=true scope='global')
public static List<String> getRecordInfo(String productOrFamilyName) {
    List<Product__c> cProductList = [SELECT ID FROM Product__c WHERE NAME = :productOrFamilyName WITH USER_MODE];
    if (cProductList.size() > 0) {
        return new List<String>{ cProductList[0].ID, 'Product__c' };
    }
    List<Product_Family__c> cProductFamilyList = [SELECT ID FROM Product_Family__c WHERE NAME = :productOrFamilyName WITH USER_MODE];
    if (cProductFamilyList.size() > 0) {
        return new List<String>{ cProductFamilyList[0].ID, 'Product_Family__c' };
    }
    return null;
}
```

---

*Analyzed from: 9 classes, 0 triggers*
*Generated: 2026-06-24*
*Source: force-app/main/default/classes/*

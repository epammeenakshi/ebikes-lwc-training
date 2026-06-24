# Project Context Index

> Navigation for AI agents. Read this file first.

| Topic | File | When to read |
|-------|------|--------------|
| Project overview | [project.md](project.md) | Before any task — purpose, stakeholders, constraints |
| Business processes | [business.md](business.md) | Understanding domain flows, order lifecycle, case handling |
| Data model | [data-model.md](data-model.md) | Working with objects, fields, relationships, SOQL queries |
| Apex patterns | [apex.md](apex.md) | Writing Apex controllers or test classes |
| LWC patterns | [lwc.md](lwc.md) | Building or modifying Lightning Web Components |
| Architecture | [architecture.md](architecture.md) | Understanding patterns, anti-patterns, integration design |
| Testing | [testing.md](testing.md) | Writing Apex tests or LWC Jest tests |
| DevOps | [devops.md](devops.md) | Deployment, CI/CD, scratch org pipeline, npm scripts |
| Integrations | [integrations.md](integrations.md) | Platform Events, LMS channels, CDC, CSP trusted sites |

## Reading Order

1. Start with `project.md` — understand what this app is and who uses it
2. Read `business.md` — understand the order lifecycle and product discovery flows
3. Read `data-model.md` — understand objects, fields, and relationships before writing SOQL or Apex
4. Read the task-specific guide (apex.md / lwc.md / testing.md) for your current work

## Quick Reference

- **Custom objects**: Product__c, Product_Family__c, Order__c, Order_Item__c
- **Platform Event**: Manufacturing_Event__e (HighVolume, PublishAfterCommit)
- **Key LWC components**: productTileList, productFilter, productTile, productCard, orderBuilder, orderItemTile, orderStatusPath, createCase, similarProducts
- **Key Apex**: ProductController (paginated product queries), OrderController (order items)
- **LMS Channels**: ProductsFiltered, ProductSelected
- **API Version**: 65.0 (Spring '25)
- **Namespace**: None

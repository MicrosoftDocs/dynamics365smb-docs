---
title: Adopt Business Central for your existing Shopify business
description: Plan how to add Business Central to your Shopify business, choose which processes to manage in each system, and prepare initial imports.
author: andreipanko
ms.author: andreipa
ms.reviewer: bholtorf
ms.topic: concept-article
ms.search.keywords: Shopify, migration, existing store, data ownership
ms.date: 12/10/2026
ms.service: dynamics-365-business-central
ms.custom: bap-template
ai-usage: ai-generated
---

# Adopt [!INCLUDE [prod_short](../includes/prod_short.md)] for your existing Shopify business

As your Shopify business grows, you might need a business management solution to connect your sales with accounting, purchasing, and inventory. By using [!INCLUDE [prod_long](../includes/prod_long.md)], you can manage those processes while keeping your existing Shopify store.

Adoption doesn't mean replacing everything that already works. The Shopify Connector lets you bring Shopify data into [!INCLUDE [prod_short](../includes/prod_short.md)] and choose which information to send back. This article helps you plan that connection, prepare your data, and start processing sales.

## Choose the role of [!INCLUDE [prod_short](../includes/prod_short.md)]

Start with what you want to achieve, rather than enabling every synchronization. You might want to bring Shopify sales into your accounting processes first, then use [!INCLUDE [prod_short](../includes/prod_short.md)] to plan purchases or manage inventory as your needs change.

For example, importing orders doesn't require you to move price or inventory management out of Shopify. If you later want [!INCLUDE [prod_short](../includes/prod_short.md)] to calculate your selling prices or stock availability, configure those exports separately. Keep exports turned off for information that you continue to manage in Shopify or another system. Learn more in [Synchronize prices with Shopify](synchronize-prices.md) and [Synchronize inventory with Shopify](synchronize-inventory.md).

Your fulfillment arrangements also affect the connection. You can keep fulfillment in Shopify or through third-party services, or send supported shipments posted in [!INCLUDE [prod_short](../includes/prod_short.md)] to Shopify. If you combine fulfillment methods, review location mappings and connector restrictions before deciding how to process orders. Learn more in [Synchronize and fulfill sales orders](synchronize-orders.md).

## Prepare your company and connect your store

Set up your [!INCLUDE [prod_short](../includes/prod_short.md)] company for the processes you chose. Before you process sales, define your chart of accounts, posting groups, and currencies. If you plan to manage inventory, also define your inventory policies. Learn more in [Setting up finance](../finance-setup-finance.md) and [Setting up inventory](../inventory-setup-inventory.md).

Connect your existing store to that company. You need the connector app and the required permissions in [!INCLUDE [prod_short](../includes/prod_short.md)], plus access to authorize the connection in Shopify. Learn more in [Get started with the Shopify Connector](get-started.md).

Use a test configuration before you allow the connector to update your live store. When you test a production Shopify store with a sandbox company, turn off the **Allow Data Sync to Shopify** toggle on the **Shopify Shop Card** page to prevent writes to Shopify. Learn more about the limitations and other test configurations in [Testing strategies](get-started.md#testing-strategies).

## Bring your Shopify records into the company

Your existing product catalog gives you a starting point for creating item records. Import Shopify products and variants, and link them to items and item variants in [!INCLUDE [prod_short](../includes/prod_short.md)]. Use item templates to create missing items or map products to items you already have. Check SKUs, barcodes, and variant structure before a bulk import to help the connector match the intended records. Learn more in [Import items from Shopify](synchronize-items.md#import-items-from-shopify).

An initial import doesn't determine where you maintain product information afterward. Choose a primary system for creating and enriching that information. You can continue receiving updates from Shopify or later switch to sending supported product updates from [!INCLUDE [prod_short](../includes/prod_short.md)]. Before changing direction, review product and variant mappings, the fields the connector updates, and the separate controls for images, prices, and inventory. Learn more in [Define item synchronizations](synchronize-items.md#define-item-synchronizations) and [Export items to Shopify](synchronize-items.md#export-items-to-shopify).

Next, decide how you want to record customers on imported sales. Import and map individual Shopify customers when you need separate customer records, or configure a default customer for orders. Learn more about creation settings, templates, and mapping in [Synchronize customers and companies](synchronize-customers.md).

Prepare accounting balances and opening inventory separately from these record imports. Importing Shopify products, customers, or orders doesn't migrate your accounting history. Inventory synchronization sends calculated availability to Shopify; it doesn't create opening item ledger balances from Shopify stock quantities. Learn more about data import options in [Import business data from other finance systems](../across-import-data-configuration-packages.md).

## Start processing sales

Decide which orders you want to start processing in [!INCLUDE [prod_short](../includes/prod_short.md)] and how to avoid recording sales that your previous finance system already accounted for. Then use your test configuration to check a complete sales flow before you start routine processing:

- Import an order and verify its item and customer mappings, currency, taxes, and posting setup.
- Process the sales document by using your chosen fulfillment flow.

Testing with writes disabled doesn't validate exports. If you plan to send updates to Shopify, use a suitable writable test configuration as described in [Testing strategies](get-started.md#testing-strategies). Don't enable writes from a sandbox company to your production store just to complete testing.

In that writable test configuration, verify any exported prices or availability in Shopify. Establish inventory balances and check location mappings before testing stock updates. Confirm that the connector doesn't overwrite information you intend to maintain in Shopify or another system.

After you verify the flow, schedule only the synchronization tasks you need and decide who monitors failures. Learn more in [Automate Shopify synchronization using the job queue](background.md) and [Troubleshoot the Shopify Connector](troubleshoot.md).

## Related information

[Shopify Connector overview](shopify-connector-overview.md)  
[Synchronize transactions and payouts](transactions-and-payouts.md)  
[Overview of tasks to set up Business Central](../setup.md)  

[!INCLUDE [footer-include](../includes/footer-banner.md)]

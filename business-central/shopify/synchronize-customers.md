---
title: Synchronize customers and companies
description: Import customers and companies from or export to Shopify. 
author: brentholtorf
ms.author: bholtorf
ms.reviewer: bholtorf
ms.date: 12/17/2026
ms.topic: how-to
ms.service: dynamics-365-business-central
ms.search.form: 30105, 30106, 30107, 30108, 30109, 
ms.custom: bap-template
ai-usage: ai-assisted
---

# Synchronize customers and companies

When you import an order from Shopify, getting the information about the customer is essential for further processing the document in [!INCLUDE[prod_short](../includes/prod_short.md)]. There are two main options for doing so, and several combinations:

* Use a special customer for all orders.
* Import the customer information from Shopify. This option is also available when you export customers to Shopify from [!INCLUDE[prod_short](../includes/prod_short.md)].

Shopify allows you to run your business to business (B2B) and direct to customer (DTC) business from one place with the power and ease of Shopify's all-in-one platform. Shopify Connector also works with different flavors of e-commerce.

While Shopify has two entities—customer and company—[!INCLUDE[prod_short](../includes/prod_short.md)] has only the customer entity, which affects how synchronization works.

When you run DTC, the buyer is created in Shopify as a customer. The customer is then imported to [!INCLUDE[prod_short](../includes/prod_short.md)] as a Shopify customer, and linked or converted to a customer.

If you run B2B, the buyer is created in Shopify as a customer linked to a company. The customer is imported to [!INCLUDE[prod_short](../includes/prod_short.md)] as a Shopify customer, and the company is imported to [!INCLUDE[prod_short](../includes/prod_short.md)] as a Shopify company and linked or converted to a customer.

To export a customer from [!INCLUDE[prod_short](../includes/prod_short.md)] to Shopify, the steps are different depending on what you want to do:

* Export a customer as a Shopify customer for DTC.
* Export a customer as a company and customer pair for the B2B flow.

> [!TIP]
> Before you configure customer synchronization, decide which system is the **system of record** for customer data. Most businesses manage customer records, payment terms, and credit limits in [!INCLUDE[prod_short](../includes/prod_short.md)] and export them to Shopify. If you run a direct-to-consumer store where new buyers sign up on the storefront, you typically import customers from Shopify into [!INCLUDE[prod_short](../includes/prod_short.md)]. Mixing both directions without a clear ownership rule can lead to conflicting records.

## Important settings when importing DTC customers from Shopify

Whether you import customers from Shopify in bulk or when you import orders, use the following settings to manage the process:

|Field|Description|
|------|-----------|
|**Customer Import from Shopify**|Select **All Customers** if you plan to import customers from Shopify in bulk; either manually using the **Sync Customers** action or via the job queue for recurring updates. Regardless of the selection, the customer information will always be imported together with the order. However, the use of this information depends on the **Customer Setup by Country/Region** page and settings in the **Customer Mapping Type** field.|
|**Customer Mapping Type**|Define how you want the connector to perform the mapping.</br></br>- **By EMail/Phone** if you want the connector to use email account and telephone information to map the imported Shopify customer to a customer in Business Central.</br></br>- **By Bill-to Info** if you want the connector to use the address of the invoice recipient to map the imported Shopify customer to an existing customer in Business Central.</br></br>- **Always take the default customer** if you want the system to use a customer from the **Default Customer No.** field. |
|**Shopify Can Update Customers**|Select this field if you want the connector to update the customers it finds when either of the **By EMail/Phone** or **By Bill-to Info** options are selected in the **Customer Mapping Type** field. When you use the **Sync Customers** action, this setting also updates the customers you imported with Shopify orders. The [customer field table](#populate-customer-information-in-business-central) describes which fields the connector updates.|
|**Auto Create Unknown Customers**| Select this field if you want the connector to create missing customers when the **By EMail/Phone** or **By Bill-to Info** options are selected in the **Customer Mapping Type** field. A new customer is created using imported data and the **Customer Template Code** defined on the **Shopify Shop Card** or **Shopify Customer Template** pages. Notice that the Shopify customer must have at least one address. Orders created via Shopify POS sales channel are often missing address details. If this option isn't enabled, you must create a customer manually and link it to the Shopify customer.|
|**Customer/Company Template Code**|Use this field together with **Auto Create Unknown Customers**.</br></br>Choose the default template to use for automatically created customers. Make sure the selected template contains the mandatory fields such as **Gen. Business Posting Group**, **Customer Posting Group**, and value-added tax (VAT) or tax-related fields.</br></br>You can define templates per country/region on the **Customer Setup by Country/Region** page, which helps calculate taxes correctly.</br></br>Learn more at [Set Up Taxes](synchronize-orders.md#address-dependent-tax-rates).|

Learn more at [How the connector chooses which customer to use](synchronize-orders.md#how-the-connector-chooses-which-customer-to-use)  

### Customer setup per country/region

When you enable a Shopify shop, the connector automatically populates the country/region setup with the countries and regions where the merchant allows shipping. You configure these settings in [Shipping and Delivery](https://www.shopify.com/admin/settings/shipping) in Shopify. For each country or region, the connector adds province or state names and codes to the **Shopify Tax Areas** section.

To refresh or complete the list later, choose the import action on the page. The action adds missing country or region and province or state rows without overwriting the tax settings in existing rows.

You can do the following for each customer using the **Customer Setup by Country/Region** page:

1. Specify the **Default Customer No.**, which takes priority over the selection in the **Customer Import from Shopify** and **Customer Mapping Type** fields. It's used in the imported sales order.
2. Define the **Customer Template Code**, which is used to create missing customers if **Auto Create Unknown Customers** is enabled. If the **Customer Template Code** is empty, then the function uses the **Customer Template Code** defined on the **Shopify Shop Card**. The system first tries to find a template for the **Country/Region Code** for the default address. If it doesn't find a template, it uses the first address.
3. If the **Customer Template Code** isn't enough to ensure correct tax calculations, use **Shopify Tax Areas** to define **Tax Area Code**, **Tax Liable**, and **VAT Bus. Posting Group** by country/region and province.

> [!NOTE]  
> The country codes are ISO 3166-1 alpha-2 country codes. Learn more at [Country Code](https://help.shopify.com/en/api/custom-storefronts/storefront-api/reference/enum/countrycode).

### Populate customer information in Business Central

A customer in Shopify has a first name, family name, email, phone number, and one or more addresses. The connector normally uses the default Shopify address. If the customer doesn't have a default address, the connector uses the first available address. When an order uses **By Bill-to Info** customer mapping, the connector can use the address that matches the order's bill-to information to create the customer.

The connector uses the same fields when it creates a customer and when it updates a customer if **Shopify Can Update Customers** is selected. For a new customer, the connector applies the customer template before it populates the fields in the following table.

|Field in [!INCLUDE[prod_short](../includes/prod_short.md)]|Source value|Behavior when updating the customer|
|------|-----------------|-----------------|
|**Name**|First and last name or company from the selected address, based on the **Name Source** field.|Replaces the existing value. If the selected source is blank, the connector uses the value from **Name 2 Source**, and then **Contact Source**.|
|**Name 2**|First and last name or company from the selected address, based on the **Name 2 Source** field.|Replaces the existing value when **Name Source** provides a value. If **Name** is blank, the connector assigns this value to **Name** instead.|
|**Contact**|First and last name from the selected address, based on the **Contact Source** field.|Replaces the existing value. If **Name Source** and **Name 2 Source** are blank, the connector assigns this value to **Name** instead.|
|**Address**|Address line 1 from the selected address.|Replaces the existing value. If the Shopify address line is empty, the connector clears this field.|
|**Address 2**|Address line 2 from the selected address.|Replaces the existing value. If the Shopify address line is empty, the connector clears this field.|
|**Country/Region Code**|Country/region from the selected address. The connector maps the country/region by ISO code.|Replaces the existing value.|
|**County**|Province or state from the selected address. The **County Source** field on the **Shopify Shop Card** page specifies whether to use the province or state code or name.|Replaces the existing value. If the Shopify province or state is empty, the connector clears this field.|
|**Post Code**|Postal or ZIP code from the selected address.|Replaces the existing value. If the Shopify postal or ZIP code is empty, the connector clears this field.|
|**City**|City from the selected address.|Replaces the existing value. If the Shopify city is empty, the connector clears this field.|
|**Phone No.**|Phone number from the selected address. If the address doesn't have a phone number, the connector uses the customer phone number.|Replaces the existing value when Shopify provides a phone number. Otherwise, the connector keeps the existing value.|
|**E-Mail**|Email address from the customer.|Replaces the existing value when Shopify provides an email address. Otherwise, the connector keeps the existing value.|
|**Tax Area Code** and **Tax Liable**|Values from the matching [customer setup per country/region](#customer-setup-per-countryregion). The connector uses the country/region code and province name to find the matching **Shopify Tax Areas** entry. If the Shopify address has no province, the connector matches only an entry with a blank province.|The connector updates both fields together, but only when the matching Shopify Tax Area entry has a **Tax Area Code**.|
|**VAT Bus. Posting Group**|Value from the same matching **Shopify Tax Areas** entry.|Replaces the existing value only when the matching entry has a **VAT Bus. Posting Group**.|

## Important settings when exporting DTC customers to Shopify

You can export existing customers to Shopify in bulk. In each case, a customer and one default address are created. You can manage the process using the following settings:

|Field|Description|
|------|-----------|
|**Can update Shopify Customers**| Enable this option if you want to generate updates later from Business Central for customers that already exist in Shopify.|

The following are requirements for exporting a customer:

* The customer must have a valid email address.
* When a country/region is selected on the customer card, make sure to fill in the **ISO Code** field. For local customers with a blank country/region, Shopify Connector uses the country/region specified on the **Company Information** page. That is especially important when you export customers with addresses that include provinces/states.
* If the customer has a phone number, the number must be unique because Shopify won't accept a second customer with the same phone number. The phone number must be in the E.164 format. Different formats are supported if they represent a number that can be dialed from anywhere in the world. The following formats are valid:

  * xxxxxxxxxx
  * +xxxxxxxxxxx
  * (xxx)xxx-xxxx
  * +x xxx-xxx-xxxx

After you create the customers in Shopify, you can send them direct invitations to encourage them to activate their accounts.

### Populate customer information in Shopify

A customer in Shopify has a first name, family name, email, and/or phone number. You can enter first and family names from the customer card in [!INCLUDE[prod_short](../includes/prod_short.md)].

|Priority|Field in the customer card|Description|
|------|------|-----------|
|1|**Contact Name**|Highest priority, if the **Contact Name** field is filled and the **Contact Source** field in the **Shopify Shop Card** contains either the *First Name and Last Name* or *Last Name and First Name* option to define how to split the values.|
|2|**Name 2**|If the **Name 2** field is filled in and the **Name 2 Source** field in the **Shopify Shop Card** contains either the *First Name and Last Name* or *Last Name and First Name* option to define how to split the values.|
|3|**Name**|Lowest priority, if the **Name** field is filled and the **Name Source** field in the **Shopify Shop Card** contains either the *First Name and Last Name* or *Last Name and First Name* options to define how to split the values.|

A customer in Shopify also has a default address. The address might contain a company and address in addition to their first name, family name, and/or phone number. You can populate the **Company** field based on data from the customer card in [!INCLUDE[prod_short](../includes/prod_short.md)].

|Priority|Field in the customer card|Description|
|------|------|-----------|
|1|**Name**|Highest priority, if the **Name Source** field in the **Shopify Shop Card** contains *Company Name*.|
|2|**Name 2**|Lowest priority, if the **Name 2 Source** field in the **Shopify Shop Card** contains *Company Name*.|

The connector converts address fields as described in the following table.

|Field in Shopify|Source and conversion|
|------|-----------|
|Country/region|The connector converts the customer's **Country/Region Code** to the **ISO Code** for the country/region. If the customer's **Country/Region Code** is blank, the connector uses the country/region from the **Company Information** page.|
|Province or state|The **County Source** field on the **Shopify Shop Card** page specifies how the connector interprets the customer's **County**. If you choose **Code**, the connector matches **County** to **County Code** in **Shopify Tax Areas**. If you choose **Name**, it matches **County** to **County** in **Shopify Tax Areas**. A matching row provides the province or state code and name that Shopify requires.|

## Export DTC customers to Shopify

### Initial sync of customers from Business Central to Shopify

1. Go to the search ![Lightbulb that opens the Tell Me feature.](../media/ui-search/search_small.png "Tell me what you want to do") icon, enter **Shopify Customers**, and choose the related link.
2. Choose the **Add Customer** action.
3. In the **Shop Code** field, enter the code. If you open the **Shopify Customers** window from the **Shop Card** page, the shop code is populated automatically.
4. Define filters on customers as required. For example, you can filter by Country/Region code.
5. Choose **OK**.

The resulting customers are automatically created in Shopify with addresses.

> [!NOTE]  
> The initial sync of customers from [!INCLUDE[prod_short](../includes/prod_short.md)] to Shopify doesn't consider the **Can Update Shopify Customers** settings.

### Sync customers

1. Choose the ![Lightbulb that opens the Tell Me feature 1.](../media/ui-search/search_small.png "Tell me what you want to do") icon, enter **Shopify shop**, and then choose the related link.
2. Select the specific shop for which you want to synchronize customers.
3. Choose the **Sync Customers** action.

Alternatively, use the **Start Customer Sync** action on the **Shopify Customers** window or search for the **Sync Customers** batch job.

You can schedule the task to be performed in an automated manner. Learn more at [Schedule recurring tasks](background.md#to-schedule-recurring-tasks).

## B2B Companies

If you use B2B in Shopify, you can create companies in addition to customers. You can link one or more individual customers to a company.

### Important settings when importing B2B companies from Shopify

The Shopify Connector imports all company locations, including billing address, payment terms, and tax IDs, which it uses for automatic entity mapping. You can view this information on the **Shopify Company Locations** page, which you open by choosing the **Shopify Locations** action on the **Shopify Companies** or **Shopify Company Card** page. The first imported location is used to create the customer and add address information and other fields on the **Customer Card** page. This location is marked as the **Default**.

If the default company location has payment terms, the connector maps them to the customer's **Payment Terms Code** when it creates a customer or your settings allow an update. Map the corresponding Shopify payment terms on the **Shopify Payment Terms Mapping** page. Learn more about the mapping and order due dates in [Payment terms mapping](synchronize-orders.md#payment-terms-mapping).

Whether you import companies from Shopify in bulk or when you import orders, use the settings in the following table to manage the process.

|Field|Description|
|------|-----------|
|**Company Import from Shopify**|Select **All Companies** if you plan to import companies from Shopify in bulk, either manually using the **Sync Companies** action or via the job queue for recurring updates. Regardless of the selection, the customer information is always imported together with the order. However, the use of this information depends on the **Customer Setup by Country/Region** page and settings in the **Company Mapping Type** field.|
|**Company Mapping Type**|Define how you want the connector to do the mapping.</br></br>- **By Email/Phone** if you want the connector to map the imported Shopify companies to an existing customer in [!INCLUDE [prod_short](../includes/prod_short.md)] using the main contact's email and phone number.</br></br>- Select **Always take the default Company** if you want to use the company in the **Default Company No.** field. </br></br>- Select **By Tax Id** if you want the connector to use tax details to map the imported Shopify companies to an existing customer in [!INCLUDE [prod_short](../includes/prod_short.md)]. Use the **Company Tax ID Mapping** field to specify where to store tax details. |
|**Company Tax ID Mapping**| Specifies whether to store company tax details in the **Registration Number** or the **VAT Registration No.** field.|
|**Shopify Can Update Companies**| Select this field if you want the connector to update the customers it finds when the **By Email/Phone** option is selected in the **Company Mapping Type** field.|
|**Auto Create Unknown Companies**| Select this field if you want the connector to create new customers when the **By Email/Phone** or **By Tax ID** option is selected in the **Company Mapping Type** field. A new customer is created using the imported data and the **Customer/Company Template Code** defined on the **Shopify Shop Card** or **Shopify Customer Template** pages.|
|**Customer/Company Template Code**|Use this field together with **Auto Create Unknown Companies**.</br></br>- Choose the default template to use for automatically created customers. Make sure the mandatory fields are filled in on the template, such as the **Gen. Business Posting Group**, **Customer Posting Group**, **Value-added tax (VAT)** or other tax-related fields.</br></br>- You can define templates per country/region on the **Customer Setup by Country/Region** page, which is useful for proper tax calculation.</br></br>Learn more at [Set up Taxes](synchronize-orders.md#address-dependent-tax-rates).|

> [!NOTE]  
> The company must have a main contact. Otherwise, the connector skips the company.
>
> The oldest location is used as source of information when creating or updating the customer in [!INCLUDE [prod_short](../includes/prod_short.md)].
> 
> Only the main contact is imported.

### Important settings when exporting B2B companies to Shopify

You can export existing customers to Shopify in bulk as a company. In each case, a company and one default location are created and one main contact. It's also possible to create a catalog.

When you export a customer as a Shopify company, the **Company ID** field is filled in with the value in the **No.** field from the **Customer Card** page, which helps traceability. Also, the connector fills in the **Company/Attention** field on the new company location with the company name. The name is used on imported orders.

|Field|Description|
|------|-----------|
|**Can update Shopify Companies**| Enable this option if you want to generate updates later from Business Central for companies that already exist in Shopify.|
|**Default Contact Permissions**| Specify which permissions must be assigned to the main contact; you can choose between **None**, **Ordering only**, and **Location admin**.|
|**Auto Create B2B Catalog**| Enable this option if you want to create a catalog that includes all products. The connector creates a catalog for each exported company and fills in the **Customer No.** field so that the catalog uses that customer's pricing context. Turn on the **Sync Prices** toggle and choose the **Sync Prices** action to publish the calculated prices. Before you enable synchronization, review the calculation conditions and catalog settings in [Price synchronization for B2B](synchronize-prices.md#price-synchronization-for-b2b).|
|**Company Tax ID Mapping**| Specifies if company tax details are stored in the **Registration Number** or the **VAT Registration No.** field.|

When you export a customer as a Shopify company, the connector uses the customer's **Payment Terms Code** to find an entry on the **Shopify Payment Terms Mapping** page for the shop. If it finds a matching entry, the connector sends the corresponding Shopify payment terms as the company location's default payment terms. The **Is Primary** setting doesn't control this mapping. Learn how to configure the mapping in [Payment terms mapping](synchronize-orders.md#payment-terms-mapping).

Before you export customers as B2B companies or company locations, check that the matching entry uses payment terms that Shopify supports for company locations:

- **NET**, with a period of 7, 15, 30, 45, 60, or 90 days.
- **FULFILLMENT**, for payment due on fulfillment.

Shopify also supports no payment terms for a company location, which means payment is due immediately. The **RECEIPT** and **FIXED** types aren't supported as company-location defaults.

Shopify Connector lets you export customers from [!INCLUDE [prod_short](../includes/prod_short.md)] as additional B2B company locations in Shopify. When you use the **Sell-to Customer** and **Bill-to Customer** fields on the company location level, you get more flexibility and convenience for managing customer information across both applications. 
Learn more at [How the connector chooses which customer to use](synchronize-orders.md#how-the-connector-chooses-which-customer-to-use).

### Export a B2B company to Shopify

#### Initial sync of B2B companies from Business Central to Shopify

1. Go to the search ![Lightbulb that opens the Tell Me feature.](../media/ui-search/search_small.png "Tell me what you want to do") icon, enter **Shopify Company**, and choose the related link.
2. Choose the **Add Company** action.
3. In the **Shop Code** field, enter the code. If you open the **Shopify Company** window from the **Shop Card** page, the shop code is populated automatically.
4. Define filters on the customer as required. For example, you can filter by Country/Region code.
5. Choose **OK**.

The resulting company and customers are automatically created in Shopify.

> [!NOTE]  
> The initial sync of companies from [!INCLUDE[prod_short](../includes/prod_short.md)] to Shopify doesn't consider **Can Update Shopify Company** settings.

When you select the **Add customer as Shopify Location** action, you can add customers as company locations. The customer you select must not already be exported.

### Sync a B2B company

1. Choose the ![Lightbulb that opens the Tell Me feature 1.](../media/ui-search/search_small.png "Tell me what you want to do") icon, enter **Shopify shop**, and then choose the related link.
2. Select the specific shop for which you want to synchronize customers.
3. Choose the **Sync Company** action.

Alternatively, use the **Start Company Sync** action on the **Shopify Company** page or search for the **Sync Company** batch job.

You can schedule the task to run in an automated way. Learn more at [Schedule recurring tasks](background.md#to-schedule-recurring-tasks).

## Import and export customer information using Shopify metafields

Shopify's platform includes data models for basic commerce concepts. However, commerce is diverse and often requires more complex or specific data models. The custom data platform lets you extend Shopify's data models and create your own by using metafields. Metafields are a flexible way to add and store additional information about a Shopify resource, such as customer, or company. The additional information stored in metafields can be almost anything related to a resource. Some examples are preferences, credit limits, loyalty programs, social media links, or segment information.

You can import and export data stored in metafields into [!INCLUDE [prod_short](../includes/prod_short.md)]. Also, there's an extensibility model that allows developers to map standard or custom fields, or other related entries in [!INCLUDE [prod_short](../includes/prod_short.md)] to metafields in Shopify.

You can edit metafields on the **Shopify Metafields** page, which you open from the **Shopify Customers**, **Shopify Customer Card**, **Shopify Companies**, or **Shopify Company Card** pages.

> [!NOTE]
> You can edit the **Shopify Metafields** page in the following cases:
>
> * For a Shopify customer, if the **Customer Import from Shopify** field is set to **None** or **With Order Import**, and the **Can Update Shopify Customers** toggle is turned on.
> * For a Shopify company, if the **Company Import from Shopify** field is set to **None** or **With Order Import**, and the **Can Update Shopify Companies** toggle is turned on.
>
> When you add a new record, the connector immediately sends a request to Shopify and stores the entry only when it gets a response with the Shopify ID for the metafield. You can't edit types that have AssistEdit functionality defined directly on the line.

If standard metafields are defined, you can use the **Get Metafield Definitions** action to get the list from Shopify. All supported metafields are imported. You only need to update the values.

> [!NOTE]
> Clearing a metafield value or deleting a metafield record in [!INCLUDE [prod_short](../includes/prod_short.md)] doesn't clear or delete the metafield in Shopify. To remove the metafield, delete it in Shopify. A later synchronization from Shopify to [!INCLUDE [prod_short](../includes/prod_short.md)] removes the corresponding local metafield record.

#### Supported metafield content types

> [!NOTE]
> Metafields definitions with *List of values* aren't supported.

**Date and time:**

* Date
* Date and time

**Measurements:**

* Dimension
* Volume
* Weight

**Number:**

* Decimal
* Integer

**Text:**

* Single line text
* Multi-line text

> [!NOTE]
> Rich text isn't supported.

**References:**

* Product
* Variant
* Collection
* File
* Metaobject
* Page
* Company
* Customer

**Other:**

* True or false
* Color
* URL
* Money

> [!NOTE]
> Link and Rating aren't supported.

**Advanced:**

* Mixed reference
* JSON

## Related information

[Shopify Connector overview](shopify-connector-overview.md)  
[FAQ for the Shopify connector](shopify-faq.md)  
[Troubleshoot the Shopify Connector](troubleshoot.md)  
[Walkthrough: Setting Up and Using Shopify Connector](walkthrough-setting-up-and-using-shopify.md)  

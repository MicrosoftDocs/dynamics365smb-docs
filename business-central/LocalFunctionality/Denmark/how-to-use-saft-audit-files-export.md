---
title: Export files in the SAF-T audit file format in Denmark
description: This article explains how to export all required data according to the SAF-T format in Denmark.
author: altotovi
ms.topic: how-to
ms.devlang: al
ms.search.keywords: SAF-T format, Denmark, audit file, Danish, export data
ms.search.form: 5264, 5266, 5267, 5270, 
ms.date: 10/08/2026
ms.author: altotovi
ms.service: dynamics-365-business-central
ms.reviewer: bholtorf
ai-usage: ai-assisted
---

# Export the SAF-T audit file format in Denmark

You can export all mandatory required data according to the Standard Audit File for Tax (SAF-T) format in Denmark. SAF-T is an international standard for the electronic exchange of reliable accounting data from organizations to a national tax authority or external auditors. Danish tax authorities use Organization for Economic Co-operation and Development (OECD) standard SAF-T as the standard file format for reporting. However, some Denmark-specific fields exist in this file export.  

## Select the SAF-T version

[!INCLUDE [prod_short](../../includes/prod_short.md)] supports two versions of the Danish SAF-T Financial format: **SAF-T DK 1.0** and **SAF-T DK 2.1**. You choose the version to use when you export audit files.

1. Select the ![Lightbulb that opens the Tell Me feature.](../../media/ui-search/search_small.png "Tell me what you want to do") icon, enter **Audit File Export Setup**, and then choose the related link.
2. In the **SAF-T Version** field, select **SAF-T DK 1.0** or **SAF-T DK 2.1**.

> [!NOTE]
> Existing companies continue to export SAF-T DK 1.0 files until you select **SAF-T DK 2.1** in the **SAF-T Version** field.

### What's different in SAF-T DK 2.1

When you export audit files in SAF-T DK 2.1, the exported files differ from SAF-T DK 1.0 files in the following ways:

- The files use the namespace and audit file version of SAF-T Financial version 2.1.
- The registration numbers of Danish customers and vendors are exported as CVR numbers.
- Every file contains the selection start and end dates, the master files, and the general ledger entries section.
- Tax codes are mandatory in the tax information of entries and documents.
- The tax totals are exported for each document.

### Data checks for SAF-T DK 2.1

Before you export audit files in SAF-T DK 2.1, [!INCLUDE [prod_short](../../includes/prod_short.md)] verifies whether your data meets the requirements of the format. If there are issues, you must resolve them before you can export the files. Verification covers the following data:

- **VAT posting setups**: each VAT posting setup must have a sales and a purchase SAF-T tax code, and each tax code must have a description.
- **G/L accounts**: every exported G/L account, including the accounts on invoice lines, must map to a standard account and have a standard account type.
- **Source codes**: you must set up the source codes of the exported general ledger entries for SAF-T.
- **Bank accounts**: the bank accounts of the company, customers, and vendors must have the information that SAF-T DK 2.1 requires.

Verification only covers the data of the sections that you export. For example, if you don't export sales invoices, it doesn't check the VAT posting setups of sales invoices.

> [!NOTE]
> The tax totals of a document are based on its VAT entries. If a posted document doesn't have VAT entries, for example because the VAT entries of the period were compressed with the **Date Compress VAT Entries** batch job, the tax totals calculate from the posted document lines instead.
>
> Posted purchase documents with reverse charge VAT don't store the VAT percentage on their lines. For these documents, the reverse charge VAT is calculated with the VAT percentage that's currently specified on the **VAT Posting Setup** page. If you changed the VAT percentage of the VAT posting setup after the document was posted, the exported tax amount and VAT percentage differ from the posted ones. The general ledger entries in the export still contain the posted amounts.
>
> To avoid this situation, don't compress VAT entries for periods that you might need to export. When VAT rates change, use the **VAT Rate Change** feature to move to new VAT posting groups instead of changing the VAT percentage of a VAT posting setup that's already used.

## Exporting audit files

Export of the SAF-T audit file format in the Danish localization is based on the **Audit File Export** Microsoft app. Learn more in [Audit file export](../../finance-how-to-export-audit-files.md)  

Learn more in [Danish Local Functionality](denmark-local-functionality.md), which provides a list of features that are specific to Denmark.

## Import audit files  

You can import SAF-T file in Danish localization. To do this, complete the following steps.

1. Select the search button ![Tell Me feature](../../media/ui-search/search_small.png "Tell me what you want to do"), enter **Import SAF-T Files**, and then select the related link.
1. On the **Import SAF-T Files** page, select **Import SAF-T File**.
1. On the attachment page, upload the SAF-T file (XML or ZIP format) by using drag and drop or by browsing to the file you want to import.  

When you finish importing the external SAF-T files, the result appears in the **Import SAF-T Files** list page.

From the **Import SAF-T Files** page, you can find details about imported SAF-T files with the specific name and the date once the file is uploaded.

> [!NOTE]
> When you import the SAF-T file, keep in mind that there are no additional actions in the system based on this information. Dynamics 365 Business Central can only keep the list of uploaded files.

## Related information

- [Financial Management](../../finance.md)  
- [Understanding the General Ledger and Chart of Accounts](../../finance-general-ledger.md)  
- [Work with Dimensions](../../finance-dimensions.md)  

[!INCLUDE[footer-include](../../includes/footer-banner.md)]

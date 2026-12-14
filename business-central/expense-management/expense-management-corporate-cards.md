---
title: Manage Corporate Card Accounting and Statements
description: Set up corporate cards, import and match transactions, validate provider statements, post settlements, and close reconciliations in Business Central.
author: jswymer
ms.topic: how-to
ms.date: 11/19/2026
ms.author: jswymer
ms.reviewer: solsen
ms.service: dynamics-365-business-central
ms.search.form: 6996, 7431, 7434, 7438, 7443, 7447
ai-usage: ai-assisted
---

# Manage corporate cards and statements

As an accountant or administrator, use corporate card accounting in [!INCLUDE[prod_short](../includes/prod_short.md)] to connect provider transactions to expenses, record settlements, and reconcile the card liability.

## Prerequisites

- Complete expense management setup, including expense users, numbering, and posting setup. On **Expense Payment Methods**, configure a method with **Reimbursement Type** set to **Credit Card** before creating drafts from transactions.
- Ask your administrator for **Expense Management - Admin** permissions for setup or **Expense Management - Edit** permissions for routine processing, plus the required bank and general ledger posting permissions. Opening **Expense Management Setup** also requires agent management rights.
- Use the **Expense Manager** role for the **Corporate Card** navigation group, or search for the pages directly.

Learn more in [Set up expense management](expense-management-setup.md) and [Set up expense users and teams](expense-management-users-teams.md).

## Set up providers and cardholders

Use separate bank accounts for the provider liability and payments.

1. [!INCLUDE[open-search](../includes/open-search.md)], enter **Corporate Card Providers**, and then choose the related link.
1. Create a provider with a **Code** and **Description**, and complete these fields.

   | Field | What to set |
   |---|---|
   | **Enabled** | Turn on to allow imports for this provider. |
   | **Feed Type** | Select the feed supported by your provider integration. |
   | **Data Exchange Definition Code** | For file imports, select a definition with mappings appropriate for the provider's file layout. |
   | **Corporate Card Bank Account No.** | Select the bank account that represents the provider liability. |
   | **Payment Bank Account No.** | Select the real bank account used to pay the provider. It must differ from the liability account. |

1. Open **Corporate Cards** and create a record for each card. Enter an internal **Card Id**, the **Provider Code**, a **Masked Card No.** ending in the card's last four digits, and the cardholder's **Expense User No.** Leave **Blocked** turned off for cards you want to import.
1. Open **Expense Management Setup**. In **Corporate Card**, choose **Corp Card Create Mode** and **Corp Card Auto Create Draft**. Review **Corp Card Date Match Window (Days)** and **Corp Card Amount Tolerance**.

Both settlement bank accounts need posting groups with G/L accounts, and their currencies must match the settlement currency.

Processing first tries to match existing expenses or report lines. For unmatched transactions, **Auto Draft** creates drafts. **Manual Link** attempts additional matching and can still create drafts if **Corp Card Auto Create Draft** is turned on. To leave unmatched transactions without drafts, use **Manual Link** with that option turned off.

## Import provider transactions

The built-in **Data Exchange**, **CSV**, and **XML** feeds require interactive file import.

1. On **Corporate Card Providers**, select the provider.
1. Choose **Import statement** and select the provider file when prompted.
1. Choose **Latest Statement** to review the import results.

Keep the original provider file. Business Central deletes its uploaded copy after the import attempt, including on failure. Don't put full card numbers or internal **Card Id** values in the imported card-identification field. Imports can identify cards by the provider and last four digits; ambiguous matches require correction.

For an installed integration that supplies an automated feed, **Import statement** downloads without prompting for a file. **Schedule import** creates a daily job queue entry in **On Hold** status. An administrator must review and enable that entry in **Job Queue Entries** before unattended imports run. File-based feeds can't be scheduled.

## Review matches and resolve exceptions

A successful import starts transaction processing, but it doesn't necessarily create expenses.

1. Open the statement from **Corporate Card Statements**.
1. Review its transactions and **Exceptions**. Check **Corporate Card Transactions** for the processing status and linked **Expense No.**.
1. Correct the reported causes, such as a missing cardholder, a blocked card, ambiguous matching, or a missing credit-card payment method.
1. On an **Imported** statement, choose **Process transactions** to process unmatched transactions and retry post-import processing failures after correcting setup.
1. Use **Open matched expense** when an expense is linked. Review any new drafts and complete the normal expense report approval and posting workflow.

**Process transactions** doesn't retry a failed file import. Investigate import errors separately. Resolving an exception isn't a substitute for correcting the underlying data.

Approval doesn't pay the card provider. Learn more in [Post expense reports](expense-management-post-reports.md).

## Validate the provider statement

Before including a statement in a settlement, confirm its completeness.

1. Open the **Imported** statement.
1. Fill in or verify **Statement No.**, **Statement Date**, **Period Start Date**, **Period End Date**, **Currency Code**, and **Statement Total** against the provider statement.
1. Choose **Validate statement** and address any errors.

Validation checks transaction counts, duplicate and rejected rows, unresolved exceptions, expense links, dates, currency, and the total. It doesn't post expenses or settle the provider balance. A validated statement can be reopened for correction only while it isn't included in a settlement.

## Post a provider settlement

A settlement records the accounting transfer between the payment bank account and the corporate card liability bank account. Posting it doesn't send a payment instruction to your bank.

1. Open **Corporate Card Settlements** and create a settlement.
1. Select **Provider Code**. Verify the bank accounts copied from the provider, and enter **Settlement No.**, **Settlement Date**, **Currency Code**, and **Settlement Amount**.
1. In **Settlement Statements**, add the validated statements using **Statement Entry No.** The amount must be positive and equal the included statements' total.
1. Choose **Set ready to post**, resolve validation errors, and then choose **Post** and confirm.
1. Use **Find entries...** to review the settlement entries.

## Close statement reconciliation

To close a statement, you need a valid posted settlement, all statement transactions posted, and exactly one matching, nonreversed liability bank entry for each transaction.

If you find a matched manual expense that you already posted to a card-payable G/L account but doesn't have a liability bank entry, an authorized accountant can use **Transfer card liability** on **Corporate Card Transactions**. Enter a posting date that's no earlier than the original report posting date. This action transfers the existing liability to the provider bank account without posting the expense or VAT again.

1. After posting the related expense reports, open the statement.
1. Review **Reconciled Transactions** and **Unreconciled Transactions**, and address missing or incorrect liability entries.
1. Choose **Close reconciliation** and confirm.

If you reverse a settlement or liability transfer, reconciliation might require review again. Address the invalidation reason and reconcile again before treating the statement as closed.

## Related information

[Set up expense management](expense-management-setup.md)

[Set up expense users and teams](expense-management-users-teams.md)

[Post expense reports](expense-management-post-reports.md)

[!INCLUDE[footer-include](../includes/footer-banner.md)]

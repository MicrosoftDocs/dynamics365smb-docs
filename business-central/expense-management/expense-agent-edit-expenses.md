---
title: Review and Edit Expenses in Expense Agent
description: Review and edit expense details in Expense Agent after AI receipt scanning or manual entry. Update the vendor, amount, category, and other fields.
author: jswymer
ms.topic: how-to
ms.date: 12/03/2026
ms.author: jswymer
ms.service: dynamics-365-business-central
ms.reviewer: solsen
ai-usage: ai-assisted
ms.update-cycle: 180-days
ms.collection:
  - bap-ai-copilot
---

# Review and edit your expenses

[!INCLUDE [online_only](../includes/online_only.md)]

After Expense Agent scans a receipt or you create an expense manually in [!INCLUDE[prod_short](../includes/prod_short.md)], take a moment to review the details and make any corrections. Accurate expenses make the approval process faster and help you stay compliant with company policy.

## Edit an expense

1. Open Expense Agent and go to the **Drafts** tab.
1. Select the expense you want to edit.
1. Update any of the following fields on the **Details** tab, as described in the following table.  

   | Fields | Description |
   | --- | --- |
   | **Merchant** | The merchant or business name. |
   | **Amount** | The expense total, including VAT when applicable. |
   | **Date** | The transaction date. |
   | **Description** | A note about the expense. |
   | **Payment method** | How the expense was paid, such as credit card or cash. |
   | **Project** | The project this expense should be charged to (if enabled by your administrator). |
   | **Project Task** | The specific project task (if enabled by your administrator). |

1. On the **Categorization** tab, you can update how the expense is categorized for reporting and policy compliance purposes. In the **Category** field, specify the type of expense, such as meals, travel, or office supplies.
1. Select **Save Changes**.

> [!NOTE]
> Expense cards show the total as **Amount incl. VAT**. The web and mobile apps don't show or let you edit the VAT breakdown. Learn more in [How Expense Agent captures VAT](expense-agent-upload-receipts.md#how-expense-agent-captures-vat).
>
> You can edit an expense as long as it isn't submitted as part of an expense report. After you submit a report, you must wait for it to be sent back before you can make changes.

### Review receipt proof after changing an expense

While preparing an expense with **Create expense without receipt**, check the **Receipt** panel after changing the category, amount, currency, date, or other expense details. The change can alter the receipt requirement or invalidate a generated declaration. If proof is required, attach the original receipt or create and certify a current declaration before finalizing the expense.

You can't use **Remove lost receipt declaration** on a report line linked to a source expense. That declaration belongs to the source expense and can't be deleted through the report. Contact your expense administrator if it needs to be corrected.

Learn more in [Create an expense without a receipt](expense-agent-upload-receipts.md#create-an-expense-without-a-receipt) and [Replace a missing receipt with a declaration in Business Central](expense-management-create-expenses.md#replace-a-missing-receipt-with-a-declaration).

## Delete an expense

1. On the **Drafts** tab, select the expense you want to remove.
1. Select **More actions** :::image type="icon" source="../media/assist-edit-icon.png":::, and then choose **Delete**.
1. Confirm the deletion when prompted.

Deleting an expense also removes it from any draft expense report it was added to.

## View expense details

On the **Drafts** tab, select **Review** on the expense report to open details of each expense in the report. On the **Submitted** tab, you can also view by selecting **Details**. The detail view shows a summary that includes the following fields.

| Fields | Description |
| --- | --- |
| **Amount and currency** | Shows the expense total. |
| **Status and compliance** | Shows the current expense status and any rule violations. When an administrator enables AI-assisted policy evaluation, it can also show policy outcomes such as **Flagged** or **Policies pending**. For an expense with policy issues, the **Summary** section shows the current explanations and evaluation times. Learn more in [How expense policy and rules compliance work](expense-agent-policy-compliance.md). |
| **Attachments** | Shows the number of uploaded receipt images or files. |

Use the detail view to quickly check an expense in draft mode before you add it to a report.

## Resolve issues flagged by AI

Sometimes the AI can't fully process a receipt. For example, if it can't identify a location or required details are missing. When it can't fully process a receipt, the expense shows a summary of what needs attention.

1. Open the expense on the **Drafts** tab.
1. To understand what's missing, review the issue summary at the top of the expense details.
1. Expand the expense details to see the affected fields.
1. Fill in or correct the flagged information.
1. Select **Save Changes**.

After you save your corrections, Expense Agent processes the expense again. If everything is resolved, the expense is added to an expense report.

## Next steps

- [Create and submit expense reports](expense-agent-expense-reports.md)  

## Related information

[Manage expenses with Expense Agent](expense-agent-overview.md)  
[Upload and process receipts with Expense Agent](expense-agent-upload-receipts.md)  
[Troubleshoot common issues in Expense Agent](expense-agent-troubleshoot.md)  

[!INCLUDE[footer-include](../includes/footer-banner.md)]

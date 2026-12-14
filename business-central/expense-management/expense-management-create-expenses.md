---
title: Create and Manage Expenses in Business Central
description: Learn how to record individual expenses, attach receipts, add itemizations and participants, and track per diem and mileage in Business Central.
author: brentholtorf
ms.topic: how-to
ms.date: 12/03/2026
ms.author: bholtorf
ms.service: dynamics-365-business-central
ms.reviewer: solsen
ms.search.form: 6974, 6975, 6988, 6989, 6992
ai-usage: ai-assisted
---

# Create and manage expenses

If you use Expense Agent when you incur a business expense, you record it in [!INCLUDE[prod_short](../includes/prod_short.md)] as an individual expense. Each expense captures the amount, date, category, and supporting details like receipts or merchant information. After you record expenses, you can add them to an expense report for submission.

However, the agent does almost all of that work for you. The expense user uploads a receipt file in the web app, and the agent handles the rest. Learn more in [Upload receipts and create expenses in Expense Agent](expense-agent-upload-receipts.md).

This article describes how to enter an expense using [!INCLUDE [prod_short](../includes/prod_short.md)] only.

> [!NOTE]
> You can create and modify individual expenses directly in [!INCLUDE [prod_short](../includes/prod_short.md)] only if the **Expense Agent** is enabled. Otherwise, you must create an **Expense Report** and add each expense as a separate line.

## Create an expense

1. [!INCLUDE[open-search](../includes/open-search.md)], enter **Expenses**, and then choose the related link.
2. Choose **New** to open a blank **Expense** card.
3. In the **Expense User No.** field, select the expense user who incurred the expense.
4. In the **Expense Category** field, choose the category that matches the type of expense.
5. In the **Expense Date** field, enter the date the expense occurred.
6. In the **Description** field, enter a brief description.
7. In the **Amount** field, enter the total amount in the expense currency.
8. In the **Merchant Name** field, enter the name of the vendor or merchant.
9. Optionally, fill in the **Receipt No.** field with the receipt or external document reference number.
10. In the **Currency Code** field, choose the currency if it differs from the local currency.
11. Optionally, in the **Project No.** field, select the project this expense should be charged to.
12. Optionally, in the **Project Task No.** field, select the specific project task.

> [!NOTE]
> The **Project No.** and **Project Task No.** fields are only visible if your administrator enabled project fields in the Expense Agent setup. Learn more in [Set up expense management](expense-management-setup.md#configure-projects).

> [!TIP]
> If your organization uses expense rules, any violations appear in the **Rule Violations** FactBox on the right side of the page. Review and address violations before submitting the expense in a report.

### Attach a receipt

You can attach receipt images or PDF files to an expense for documentation purposes.

1. On the **Expense** card, the **Attachments** pane in the FactBox shows attached files.
2. Choose **Attachments** pane, choose **Documents**, and then choose **Upload Files**.

If you attach a PDF, a **Preview** FactBox displays the document directly on the expense card.

### Replace a missing receipt with a declaration

If your administrator turns on **Allow No Receipt**, you can create replacement proof when an original receipt isn't available. The expense must be **Open**, must not belong to an expense report, and must not already have an original receipt attached.

Use **No Receipt** if the receipt is lost, missing, or the merchant never provided one. Although Business Central records the type as **Lost Receipt**, the option isn't limited to receipts you previously had and lost.

1. Create or open the expense and complete its details, including the expense user, date, description, and amount.
1. In **Reason Receipt Is Unavailable**, explain why you don't have the original receipt.
1. Select **No Receipt**.
1. Confirm that the original receipt is unavailable and that the expense information is accurate.
1. Review the generated **No Receipt Declaration** PDF in the expense attachments.

Business Central sets **No Receipt Type** to **Lost Receipt** and **Compliance Status** to **Non-Compliant**. The PDF is replacement proof, not an original receipt. The expense report must be approved before posting, even if the usual approval settings are off.

Changes to details such as the category, date, description, merchant, currency, amount, justification, or reason invalidate the declaration. Select **No Receipt** again and confirm the declaration before releasing the expense. Release is blocked if the declaration is missing or no longer current.

If you find the original receipt before the expense is added to a report, select **Cancel No Receipt**, confirm, and then attach the original receipt. The expense must be **Open**. Business Central blocks release if both an original receipt and a lost-receipt declaration remain on the expense.

For small expenses, your category might allow **Receipt not needed** instead. This exemption doesn't require a declaration. Learn more in [Configure receipt requirements and limits](expense-management-categories-rules.md#configure-receipt-requirements-and-limits).

### Add itemizations

For expenses that require itemization (based on the category), you can break down the total amount into line items.

1. On the **Expense** card, choose the **Itemizations** action.
2. Add line items with the relevant details and amounts.

> [!IMPORTANT]
> The **Total Amount** of all lines in the **Expense Itemizations** page must exactly match the **Expense Amount**.

### Add participants

For expense categories that require participants, such as business meals, you can list the attendees.

1. On the **Expense** card, choose the **Participants** action.
2. Add each participant with their name and type.

### Record a mileage expense

When the expense category requires mileage details, more fields appear in the **Travel** section.

1. Create an expense and select a mileage category.
1. In the **Starting Point** field, enter where the trip began.
1. In the **Ending Point** field, enter the destination.
1. If your organization uses vehicle-specific rates, select a **Vehicle Type**.
1. In the **Mileage** field, enter the one-way distance.
1. If the trip was a round trip, turn on **Round Trip**. The **Total Mileage** field doubles the distance automatically.

Business Central selects a rate for the **Expense Date**, **Vehicle Type**, and currency. If no mileage rate setup record matches, Business Central uses **Standard Rate of Mileage**. Learn more in [Set up mileage rates for expense management](expense-management-mileage-rate-setup.md).

### Record a per diem expense

When the expense category requires per diem details, the **Travel** section shows date and time fields.

1. Create an expense and select a per diem category.
2. In the **Expense Location** field, choose the travel destination.
3. In the **Starting Date and Time** field, enter when the travel period began.
4. In the **Ending Date and Time** field, enter when it ended.
5. Choose the **Per Diem** action to view or edit the calculated per diem entries.

[!INCLUDE [prod_short](../includes/prod_short.md)] calculates the per diem amount based on the rates and rules configured on the **Expense Agent Setup** and **Expense Management Rules** pages. So, before start, be sure you have properly configured whole setup.

### Billing and reimbursement fields

The **Billing** FastTab on the **Expense Card** page lets you specify more details.

| Fields | Description |
| -- | -- |
| **Refundable** | Indicates whether the expense complies with company policy and is accepted as a business expense. The expense category sets the default. Employee-paid nonrefundable expenses don't create general ledger or expense ledger entries. Company-paid nonrefundable amounts create accounting entries to recover the amount from the employee. |
| **Reimbursement Type** | Specifies how to process reimbursement based on the payment method. For **Employee Paid** expenses, the refundable portion is reimbursed to the employee. **Credit Card** and **Company Paid** expenses aren't reimbursed because the company already paid. Their nonrefundable portions are recovered from the employee. |
| **Non-Refundable Amount** | Specifies the portion that isn't accepted as a business expense. It reduces the employee's reimbursement for employee-paid expenses or represents an amount to recover for company-paid expenses. Available when **Refundable** is on and the category doesn't require itemization. |
| **Reimbursable Amount** | The amount owed to the employee. For fully refundable company-paid expenses, the amount is zero because the company already paid. Company-paid nonrefundable amounts make this value negative to show that the employee owes the company. |
| **Payment Method Code** | The payment method used for this expense, such as **Cash**, **Credit Card**, or **Company Paid**. Changing the method recalculates the reimbursable amount. |
| **Billable** | Turn on this toggle to bill a customer for the expense. When you post the expense report, [!INCLUDE [prod_short](../includes/prod_short.md)] creates a sales invoice for the customer. |
| **Billable to Customer** | Specify which customer to bill. |

#### Understand refundable versus reimbursable

The terms *refundable* and *reimbursable* describe different aspects of an expense:

- **Refundable** means the expense complies with company policy and is accepted as a valid business expense. The default value comes from the expense category, but you can change it on individual expenses if you have permission. Employee-paid nonrefundable expenses remain recorded but don't create general ledger or expense ledger entries. If the company paid a nonrefundable amount, posting creates accounting entries to recover that amount from the employee.
- **Reimbursable** means the employee paid out of pocket and is eligible to receive money back. A fully refundable expense paid with a company credit card or bank account has no reimbursement because the company already covered the cost. A company-paid nonrefundable amount produces a negative **Reimbursable Amount**, which represents money owed by the employee.

When itemization is required, individual subcategory lines can have different refundable settings. For example, a hotel receipt might have the room charge as refundable while a minibar charge is marked as nonrefundable. If the employee paid, only the refundable portion is reimbursed. If the company paid, the nonrefundable portion is recovered from the employee.

### Connect an expense to a project

You can link an expense to a project for tracking and billing purposes.

1. On the **Expense** card, in the **Billing** section, fill in the **Project No.** field.
2. In the **Project Task No.** field, select the relevant project task.

When you post the expense report, [!INCLUDE [prod_short](../includes/prod_short.md)] creates a project ledger entry and the standard expense and employee ledger entries.

## Expense dimensions

You can assign global dimensions to an **Expense** using the **Dimensions** FastTab, and add additional dimensions by selecting the **Dimensions** action. 

> [!NOTE]  
> The Expense automatically inherits default dimensions from the **Expense User** (based on the linked **Employee**) or from the selected **Project No**.  

## Release an expense

Before an expense can be added to an expense report, it must be released.

1. On the **Expense** card, choose the **Release** action, or press <kbd>Ctrl</kbd>+<kbd>F9</kbd>.

To make changes to a released expense, choose **Reopen** first.

## Create an expense report from an expense

You can quickly create a new expense report directly from an expense.

1. On the **Expense** card, choose **Create Expense Report**.


## Next steps

[Create and submit expense reports](expense-management-submit-report.md)

## Related information

[Set up expense categories, rules, and policies](expense-management-categories-rules.md)

[Set up mileage rates for expense management](expense-management-mileage-rate-setup.md)

[Manage employee expenses](expense-management-overview.md)  

[!INCLUDE[footer-include](../includes/footer-banner.md)]

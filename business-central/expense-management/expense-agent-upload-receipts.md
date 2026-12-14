---
title: Upload Receipts and Create Expenses in Expense Agent
description: Upload receipts for AI extraction, create mileage expenses, or record expenses without an original receipt under your organization's policy in Expense Agent.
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

# Upload receipts and create expenses in Expense Agent

[!INCLUDE [online_only](../includes/online_only.md)]

When you upload a receipt to Expense Agent in [!INCLUDE[prod_short](../includes/prod_short.md)], AI scans the image and extracts key details like the merchant name, total amount, transaction date, and expense category. If processing succeeds, Expense Agent automatically adds the expense to a draft report. If information is missing or invalid, you can open the expense and correct it. You can also create mileage expenses directly from the dashboard by entering your trip details.

If your organization allows it, you can also [create an expense without a receipt](#create-an-expense-without-a-receipt). Depending on the category and amount, you can use a receipt exemption or explain why the original receipt is unavailable.

> [!TIP]
> Using your phone or tablet? The Expense Agent mobile app lets you capture receipts with your camera, scan documents, and work offline. Learn more in [Use the Expense Agent mobile app](expense-agent-mobile-app.md).

## Upload a receipt in the web app

1. Open Expense Agent and go to **Expense reports**.
1. Drag and drop your receipt file onto the **Upload receipt (or drop here)** area, or select it to browse for a file on your device. You can also drop an entire folder of receipts to upload multiple files at once.
1. Wait for the upload to complete.

Expense Agent supports JPEG, PNG, GIF, WebP, HEIC, HEIF, and PDF files up to 10 MB, including printed invoices, digital PDFs, and handwritten receipts such as taxi slips.

> [!NOTE]
> As the web app reminds you: "Files are processed using AI. Review for accuracy." Always check the extracted details before submitting an expense.

> [!TIP]
> Expense Agent uses AI to process receipts, so it works well with handwritten receipts like taxi receipts, not just printed or digital ones. If a field isn't detected correctly, you can always edit it manually.

### What happens after you upload a receipt

Expense Agent extracts and validates the receipt information.

- If processing succeeds, Expense Agent adds the expense to a suitable existing draft report. If no suitable report exists, it creates a new one.
- If information is missing or invalid, the expense shows what needs attention. Open the expense, correct the affected fields, and save your changes. Expense Agent then continues processing and assigns the expense to a report when validation succeeds.

Report matching uses the expense date and the contents of existing draft reports. It isn't limited to reports containing expenses with the exact same date.

For a draft report linked to an approved travel request, matching uses the request's expected start and end dates instead of the report's calendar month. Receipts dated up to three days before or after the trip can also be considered. If several reports could match, Expense Agent evaluates which report is suitable. Check the assignment after processing and [move the expense to a different report](expense-agent-expense-reports.md#move-an-expense-to-a-different-report) if needed.

Travel-linked reports are available only in environments that support travel requests. Learn more in [Plan and submit travel requests](expense-agent-travel-requests.md).

## Create an expense without a receipt

Use this workflow when you don't have an original receipt. The receipt might be lost, missing, or never provided by the merchant. Although the action is named **Declare lost receipt**, you can use the declaration for any of these situations when your organization allows it.

Your administrator must turn on **Allow No Receipt**, and you must be online with access to the selected company. Mileage and per diem categories use their own workflows and aren't available in this category list.

1. In the web app's **Quick actions** panel, select **Create expense without receipt**. To add the expense to a specific draft report, open that report's menu and select **Add expense without receipt**.
1. Enter a description, merchant, date, positive amount, and currency, and select an expense category. Complete any other required details.
1. Wait for the **Receipt** panel to check the requirements for the category and amount.
1. If the panel shows **No receipt needed**, you can continue without an attachment. You can still select **Add receipt (optional)** if you have supporting proof.
1. If the panel shows **No receipt attached**, select **Add original receipt** to attach a receipt, or select **Declare lost receipt**.
1. To create a declaration, enter the reason the original is unavailable and select the certification checkbox. You confirm that the expense has a legitimate business purpose, the information is accurate, and you haven't already claimed reimbursement for it.
1. If you're creating a declaration, select **Save declaration**. Business Central generates and attaches a **No Receipt Declaration** PDF. Review it in the **Receipt** panel, which shows **Declaration attached**.
1. Select **Save** to finalize the expense and continue report assignment. Saving a declaration alone doesn't finalize the expense or submit an expense report.

If you select **Save** while a required receipt is still missing, the app can ask you to complete the declaration and select **Certify and finalize** instead.

The **Receipt** panel stays visible even when no attachment is required. The panel distinguishes **No receipt needed**, **No receipt attached**, **Declaration attached**, and **Receipt attached**, so you can check what proof supports the expense.

> [!IMPORTANT]
> A declaration is replacement proof, not an original receipt. Business Central records the expense's **Compliance Status** as **Non-Compliant**, and the expense report must be approved before posting. The app can show **Compliant** for the receipt check once a declaration is attached. That badge means the receipt requirement is satisfied, not that the declaration is an original receipt or that the report is approved.

Changing the expense details can invalidate a declaration or change whether proof is required. Review the **Receipt** panel again and create a new declaration if prompted. Changing the reason in the declaration dialog clears the certification checkbox, so you must certify the revised reason again.

As you complete the core details, the app saves them to a draft. If you leave the editor or an operation fails, close it and refresh the expense list before creating another expense. Your draft might already exist.

Learn more in [Configure receipt requirements and limits](expense-management-categories-rules.md#configure-receipt-requirements-and-limits) and [Create and submit expense reports](expense-agent-expense-reports.md).

## Automatic currency conversion

When you upload a receipt in a foreign currency, Expense Agent automatically converts the amount to your company's local currency. When you open the created expense, you see both the original amount and the local amount.

All totals in the expense report displayed in the web app use the local currency, so you can easily track spending across different countries/regions.

> [!IMPORTANT]
> If the currency extracted from an uploaded receipt does not exist in Business Central, a validation error is shown during processing with the message: _The expense data couldn't be validated_.
>  
> When you open the expense, the **Amount** field is highlighted, displaying the error: _The currency value is not recognized_.  
>  
> To continue, contact your administrator to add the missing currency to [!INCLUDE [prod_short](../includes/prod_short.md)], and then retry the process.

## Create a mileage expense

If you use your private vehicle for business purposes, you can create a mileage expense directly from the Expense Agent without uploading a receipt.

The travel distance is calculated based on the selected route. The reimbursement amount uses your company's configured mileage rates.

1. On the dashboard, choose **Create mileage expense** in the **Quick actions** panel.  
1. In the **Starting point** field, enter or search for the departure location.  
1. In the **Ending point** field, enter or search for the destination.  
1. Review the route displayed on the map. If multiple route options are available, select the route that reflects your actual journey from the list or directly on the map.
1. If the trip includes a same-day return, enable **Same-day round trip** to include the return distance.  
1. If your organization uses vehicle-specific rates, in **Vehicle type**, select a vehicle type.
1. Review the **Mileage** and **Amount** fields.  
1. Select **Create**.  

The mileage expense is created and processed like any other expense and is automatically added to an expense report.

Expense Agent estimates the amount shown before you create the expense by using the expense date and **Vehicle type**. The preview doesn't consider currency-specific mileage rate records. When you create the expense, Business Central performs the currency-aware calculation and stores the authoritative reimbursement amount. The saved amount can differ from the preview. Administrators configure rates on the **Mileage Rate Setup** page. Learn more in [Set up mileage rates for expense management](expense-management-mileage-rate-setup.md).

> [!NOTE]
> The **Create mileage expense** action is only available if your administrator configured at least one expense category with mileage enabled in [!INCLUDE[prod_short](../includes/prod_short.md)]. If the action appears dimmed, ask your administrator to enable mileage on an expense category.

> [!NOTE]  
> The expense category can't be changed, as only mileage-type categories are supported in this flow.

> [!NOTE]  
> After the expense is created, a screenshot of the selected route is attached to the expense record.

## Send a receipt by email

You can also send receipts to Expense Agent by email. Email is a convenient way to submit receipts from your phone or forward digital invoices directly.

> [!IMPORTANT]
> Send the email from the company email address registered to your expense user record in Business Central. Only receipts sent from this registered email address are processed. Learn more in [Set up expense users and teams](expense-management-users-teams.md).

1. Open your email application, such as Outlook.
1. Create a new email and address it to your organization's expense mailbox. Ask your administrator for the email address if you don't have it.
1. Attach one or more receipt files to the email. You can attach photos of paper receipts taken with your phone, PDF invoices, or scanned receipts.
1. Send the email.

Expense Agent processes each attachment and creates a separate expense for each receipt. You can review and edit the created expenses in **Expense reports**.

After you send the email, the expense shows as **Processing** while AI analyzes the receipt. The same validation and automatic report-assignment flow used for web uploads then applies.

## How Expense Agent captures VAT

If your organization has enabled VAT reclaim, Expense Agent identifies VAT information on an uploaded receipt. A receipt can contain more than one VAT rate. For each rate, the agent captures the VAT percentage, VAT base, VAT amount, total amount, and expense category or subcategory. When the expense is added to a report, the configured category or subcategory provides the default reclaim percentage.

Expense cards in the web and mobile apps show the receipt total as **Amount incl. VAT**. The apps don't show or let you edit the extracted VAT breakdown. The extracted values remain suggestions. An accountant reviews and corrects the VAT breakdown in [!INCLUDE [prod_short](../includes/prod_short.md)] and approves or rejects each reclaim before the expense report is posted. This review is required even when the receipt was processed automatically.

Learn how administrators configure the calculation in [Set up VAT reclaim](expense-management-setup.md#set-up-vat-reclaim). Learn how approver complete the review [Review VAT reclaim](expense-management-approve-reports.md#review-vat-reclaim).

## Review scanned receipt details

AI suggests values for the following fields based on what it detects in your receipt:

- **Merchant** - The business or merchant name.
- **Amount** - The total amount on the receipt.
- **Date** - The transaction date.
- **Project** - The project code (if project tracking is enabled and detected).
- **Category** - The expense category, such as meals, travel, or office supplies.

To review and adjust the details:

1. Open the expense.
1. Check each suggested field and correct any values that don't look right.
1. Add a description or any extra details if needed.
1. Select **Save**.

> [!TIP]
> AI does a great job with clear, well-lit receipt photos. If a field isn't detected correctly, you can edit it manually. Blurry or folded receipts might need more manual corrections.

## Real-time processing status

Expense Agent keeps you updated as your receipt moves through processing:

| Status | What it means |
|---|---|
| **Processing** | AI is scanning your receipt and extracting details. |
| **Open** | Scanning is complete. The expense is ready for your review. |

You can continue working while receipts process; there's no need to wait. Come back to **Expense reports** to check on your uploads at any time.

## Next steps

- [Review and edit your expenses](expense-agent-edit-expenses.md)  
- [Create and submit expense reports](expense-agent-expense-reports.md)  

## Related information

[Manage expenses with Expense Agent](expense-agent-overview.md)  
[Use the Expense Agent mobile app](expense-agent-mobile-app.md)  
[Review and edit expenses in Expense Agent](expense-agent-edit-expenses.md)  
[Set up mileage rates for expense management](expense-management-mileage-rate-setup.md)

[Troubleshoot common issues in Expense Agent](expense-agent-troubleshoot.md)

[!INCLUDE[footer-include](../includes/footer-banner.md)]

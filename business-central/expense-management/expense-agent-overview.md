---
title: Expense Agent Overview for Business Central
description: Use Expense Agent to capture receipts, track expenses, plan travel requests, and submit expense reports for approval with Business Central.
author: jswymer
ms.topic: overview
ms.date: 12/03/2026
ms.author: jswymer
ms.service: dynamics-365-business-central
ms.reviewer: solsen
ai-usage: ai-assisted
ms.update-cycle: 180-days
ms.collection:
  - bap-ai-copilot
---

# Manage expenses with Expense Agent

[!INCLUDE [online_only](../includes/online_only.md)]

Expense Agent is an AI-powered expense management app that makes it easy for employees to capture receipts, track spending, and submit expense reports in [!INCLUDE[prod_short](../includes/prod_short.md)]. Whether you're at your desk or on the go, Expense Agent helps you stay on top of business expenses with minimal effort.

## What Expense Agent does

Expense Agent handles the heavy lifting of expense management so you can focus on your work.

- **Receipt scanning** — Upload a photo or file of your receipt, and AI detects the merchant, amount, date, and category for you. You review the details and make changes if needed.
- **Mileage expenses** — Create mileage expenses directly from the dashboard. Enter your starting point and ending point, and the app calculates the distance and reimbursement amount based on your company's mileage rate.
- **Expenses without receipts**: If your organization allows it, enter an expense without an original receipt in the web or mobile app. The category and amount determine whether proof is needed. When required proof is missing, explain why and certify a declaration that Business Central generates and attaches as a PDF. Learn more in [Create an expense without a receipt](expense-agent-upload-receipts.md#create-an-expense-without-a-receipt).
- **Expense tracking** — Keep all your business expenses in one place with full details, attachments, and policy status.
- **Expense reports** — Group related expenses into reports and submit them for approval in a few steps.
- **Travel requests**: Plan a trip, add travelers and estimated costs, and request approval before spending. When the connected Business Central environment supports travel requests, you can use them in both the web and mobile apps.
- **Policy compliance** — Business Central checks deterministic rules, and Expense Agent can use AI to evaluate natural-language policies. Administrators configure AI-assisted policy evaluation through **Configure Expense Agent** assisted setup. Submitters can check draft reports when the action is available, and approvers can review the results.
- **Approval workflows**: Approvers can review, approve, or send back expense reports and travel requests. For reports that need interim approval before final approval, use [!INCLUDE[prod_short](../includes/prod_short.md)] to assign the interim approver and complete both stages.

## Open Expense Agent

To get started, go to [Expense Agent](https://app.expenses.dynamics.com/) in your browser. You can also send receipts by email.

## Ways to use Expense Agent

You can work with Expense Agent in three ways:

- **Web app** — Open [Expense Agent](https://app.expenses.dynamics.com/) for the full experience. Upload receipts by dragging them onto the **Upload receipt (or drop here)** area, create and edit expenses, build expense reports, and track approvals.
- **Mobile app** — Use the dedicated Expense Agent mobile app on your phone or tablet to capture receipts with your camera, scan multi-page documents, and upload receipts even when offline. Learn more in [Use the Expense Agent mobile app](expense-agent-mobile-app.md).
- **Email** — Send receipt photos or PDFs as attachments to your organization's expense mailbox. Expense Agent processes the attachments and creates expenses automatically.
<!-- not available yet  **Teams Copilot agent** — Submit expenses conversationally in Microsoft Teams. For example, type "@ExpenseAgent submit lunch receipt for $45," upload a photo, and confirm the details — all without leaving your chat.
- **Microsoft 365 Copilot chat** — Use Copilot chat to interact with Expense Agent across Microsoft 365 apps.-->

> [!NOTE]
> You don't need a [!INCLUDE [prod_short](../includes/prod_short.md)] license to use Expense Agent through the web app, email, or Copilot chat. These channels use Copilot credits instead. Learn more in [Manage employee expenses](expense-management-overview.md).

## How expenses flow

Every expense moves through a straightforward lifecycle:

1. You upload a receipt or create an expense. Expense Agent processes the information and identifies anything that needs your attention.
1. You review the expense and add it to a draft report.
1. You submit the report for approval. You can't edit the report while it is under review.
1. The approver approves the report or sends it back with comments. If the report is sent back, you can correct and resubmit it.

> [!IMPORTANT]
> The web and mobile apps don't currently support the complete interim approval flow. For reports with an interim approver, use [!INCLUDE[prod_short](../includes/prod_short.md)] for both approval stages. Learn more in [Review and approve expense reports](expense-management-approve-reports.md#assign-an-interim-approver).

Rule and policy compliance indicators are separate from this workflow. They show whether an expense has an unresolved rule violation, a potential policy issue, or a policy evaluation that isn't current. Learn more in [How expense policy and rules compliance work](expense-agent-policy-compliance.md).

### Plan a trip before you incur expenses

If your environment supports travel requests, you can submit the trip's purpose, dates, travelers, estimated costs, and optional per diem details for approval. Business Central creates linked expense reports when the request is approved. You then record actual expenses and submit your report for a separate expense approval.

Learn more in [Plan and submit travel requests in Expense Agent](expense-agent-travel-requests.md).

## Get started with Expense Agent

Ready to dive in? Start with these articles:

- [Use the Expense Agent mobile app](expense-agent-mobile-app.md)
- [Upload receipts and create expenses in Expense Agent](expense-agent-upload-receipts.md)
- [Review and edit your expenses](expense-agent-edit-expenses.md)

## Related information

[Manage employee expenses in Business Central](expense-management-overview.md)  
[Use the Expense Agent mobile app](expense-agent-mobile-app.md)  
[Upload receipts and create expenses in Expense Agent](expense-agent-upload-receipts.md)
[Review and edit expenses in Expense Agent](expense-agent-edit-expenses.md)  
[Create and submit expense reports](expense-agent-expense-reports.md)  

[Plan and submit travel requests](expense-agent-travel-requests.md)

[Approve or send back expense reports](expense-agent-approve-reports.md)  
[How expense policy compliance works](expense-agent-policy-compliance.md)  
[Troubleshoot common issues in Expense Agent](expense-agent-troubleshoot.md)

[!INCLUDE[footer-include](../includes/footer-banner.md)]

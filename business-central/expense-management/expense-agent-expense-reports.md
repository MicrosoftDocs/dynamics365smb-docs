---
title: Create and Submit Expense Reports in Expense Agent
description: Learn how to create expense reports, add expenses, move expenses between reports, and submit reports for approval in Expense Agent.
author: jswymer
ms.topic: how-to
ms.date: 11/04/2026
ms.author: jswymer
ms.service: dynamics-365-business-central
ms.reviewer: solsen
ai-usage: ai-assisted
ms.update-cycle: 180-days
ms.collection:
  - bap-ai-copilot
---

# Create and submit expense reports in Expense Agent

[!INCLUDE [online_only](../includes/online_only.md)]

Expense Agent allows grouping related expenses together so you can submit them for review and approval as a batch. For example, you might create a report for a specific business trip or a monthly set of expenses. You can add expenses when you create a report or add them later.

## Create an expense report

When Expense Agent processes an expense, it adds the expense to a suitable draft report. If no suitable report exists, it creates a new report. No manual action is required for this report creation.

Report matching considers the expense date and existing draft reports. Expenses in the same period aren't necessarily assigned to the same report. Once created, the report is available in the **Drafts** tab.

### Use a report created from a travel request

If your environment supports travel requests, Business Central creates linked expense reports when a request is approved. You see your own linked report in **Drafts**. Report matching uses the request's expected trip dates instead of the report's calendar month. Receipts dated up to three days before or after the trip can also be considered.

Review the assigned expenses and move any that belong in another report. Travel approval doesn't replace expense report approval. You still review and submit the report after you add your actual expenses.

If your linked report was deleted, the approved travel request offers **Create expense report**. Learn more in [Plan and submit travel requests](expense-agent-travel-requests.md).

### Edit an expense report name

To rename an expense report: 

1. Select **More actions** :::image type="icon" source="../media/assist-edit-icon.png"::: on the report.
1. Choose **Edit report name**.
1. Enter the new name and select **Save**.

## Add expenses to a report

You can add new receipts to an existing draft report:

1. On the **Drafts** tab, select the report.
1. Select **More actions** :::image type="icon" source="../media/assist-edit-icon.png":::, and then choose **Add receipt**.
1. Select the receipt you want to include.
1. Select **Open**.

After processing, the selected receipt is added as a new expense line in the report.  

## Move an expense to a different report

To move an expense to another report:

1. Open the expense report containing the expense by selecting **Review**.
1. Select the expense line, then choose **More actions** :::image type="icon" source="../media/assist-edit-icon.png":::.
1. Select **Move**.
1. In the **Move to open or new report** dialog:
   - Select an existing report and choose **Move here**, or  
   - Select **+ Create new report**, enter a name, select **Create**, and confirm **Move here**

The expense is removed from the current report and added to the selected report.   

## Optionally check policies before you submit

Your organization might have policies that your expenses must comply with. If Expense Agent is set up for pre-submission policy evaluation, you can check a report before submission to understand what your approver will see.

To check the policies for a draft expense report before submitting:

1. In the Expense Agent web app, go to the **Drafts** tab.
1. On the expense report, select **More actions** :::image type="icon" source="../media/assist-edit-icon.png":::, and then select **Check policies with AI**.
1. Review the results for any **Flagged** expenses.
1. If an expense is flagged, you can either:
   - Edit the expense to fix the issue. If the change makes the evaluation outdated, the status changes to **Policies pending**.
   - Keep the expense as-is and submit the report to your approver for a decision.

The **Check policies with AI** action is available only for draft reports when AI-assisted policy evaluation is enabled. The action is disabled when the report doesn't need evaluation. Depending on the report view, the menu can show **No policies to check** or **Policies already checked**. If the action isn't present, ask an administrator to review **Evaluate compliance with AI** in **Configure Expense Agent** assisted setup. Learn more in [Configure AI-assisted policy evaluation](expense-management-setup.md#configure-ai-assisted-policy-evaluation).

## Submit an expense report

When the report is ready for approval:

1. Open the report by selecting **Review**.  
1. Review all expense lines to ensure accuracy.  
1. Select **Submit**.  
1. Confirm the submission when prompted.  

The report status changes to **Submitted**, and the approver is notified. The report becomes read-only during the review process and is moved from the **Drafts** tab to the **Submitted** tab.

The app's status labels differ from the statuses in Business Central. Learn more in [Compare Business Central and app statuses](expense-management-approval-flows.md#compare-business-central-and-app-statuses).

> [!TIP]
> Before you submit, check for any policy warnings on your expenses. Resolving issues upfront helps speed up the approval process.

## View your expense report history

Go to the **History** tab to see what happened to your expense reports. When travel requests are supported, their timelines also appear in history.

1. Open Expense Agent and go to the **History** tab.
1. Select a report to expand its activity timeline.
1. Review the timeline, which includes submission, the approver's decision with any comments, and the policy evaluation entry recorded at submission.

The policy evaluation entry reflects the results as they were at the time of submission, even if you later edit an expense or your organization updates a policy. Learn more in [How expense policy and rules compliance work](expense-agent-policy-compliance.md#review-the-submission-policy-snapshot). The history also includes posted reports, so you can look back at a report after it's reimbursed.

For a report created from a travel request, the **Created** event identifies the approved request. The travel request has a separate timeline that records its approval and linked report creation.

## Related information

[Expense Agent overview](expense-agent-overview.md)  

[Plan and submit travel requests](expense-agent-travel-requests.md)

[Approve or send back expense reports](expense-agent-approve-reports.md)  
[Edit and manage expenses](expense-agent-edit-expenses.md)  
[Troubleshoot common issues in Expense Agent](expense-agent-troubleshoot.md)  

[!INCLUDE[footer-include](../includes/footer-banner.md)]

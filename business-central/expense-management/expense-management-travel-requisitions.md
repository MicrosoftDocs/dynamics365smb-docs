---
title: Manage Travel Requests in Business Central
description: Learn how to create, submit, track, and close travel requests, estimate travel costs, and link approved requests to expense reports in Business Central.
author: jswymer
ms.topic: how-to
ms.date: 11/19/2026
ms.author: jswymer
ms.service: dynamics-365-business-central
ms.reviewer: solsen
ms.search.form: 7136, 7129, 7137, 7101
ai-usage: ai-assisted
---

# Manage travel requests

Travel requests help organizations review planned travel before employees incur expenses. A request records the purpose, travelers, dates, estimated costs, and travel policy acknowledgment. After approval, you can link a request to an expense report and compare posted spending with the total expected amount.

You can also [plan and submit trips in the Expense Agent web and mobile apps](expense-agent-travel-requests.md).

## Before you start

To create and manage travel requests, you need the **Expense Management - Edit** permission set. To view requests, you need **Expense Management - Read**. Administrators who configure expense management can use **Expense Management - Admin**.

Complete these setup tasks:

- Set up an expense user for each person who requests travel or is added as a traveler.
- Set up the expense categories, G/L accounts, posting groups, currencies, and dimensions that your organization uses for travel expenses.
- For requests that include per diem, set up a rule for the expense location and an active category with **Expense Detail Required** set to **Per Diem**. The rule must be effective on the trip start date and have a **Daily Rate** condition. Learn more in [Set up per diem and mileage allowances](expense-management-per-diem-mileage.md#per-diem-from-approved-travel-requests).
- If Expense Agent is enabled, use the **Expense Approval Setup** page to assign an **Approver No.** to each **Expense User No.** that submits requests.

The **Spend Request No. Series** field on the **General Ledger Setup** page is optional. This field uses the internal name *spend request* because travel requests use that underlying record. If you configure the field, travel requests use the defined numbering scheme. Otherwise, [!INCLUDE[prod_short](../includes/prod_short.md)] derives the next sequential number when you create a request.

Learn more in [Set up expense users and teams](expense-management-users-teams.md) and [Set up expense management](expense-management-setup.md).

## Create and complete a travel request

1. [!INCLUDE[open-search](../includes/open-search.md)], enter **Travel Requests**, and then select the related link.
1. Select **New** to open a **Travel Request** card.
1. In **Requested For**, select the expense user whose travel is being requested. The selected expense user is automatically added to **Travelers**.
1. Enter the **Purpose**, **Currency Code**, and **Total Expected Amount**.
1. Enter the **Expected Start Date** and **Expected End Date**.
1. If the request includes per diem costs, turn on **Per Diem Included** and select an **Expense Location**. Enter the **Actual Start Date and Time** and **Actual End Date and Time** before releasing the request. These date and time fields are required for per diem.
1. Turn on **Travel Policy Acknowledgment** after the traveler acknowledges the policy.
1. Specify the shortcut dimensions, or select **Dimensions** to add other dimensions.
1. Select **Travelers** and add any other expense users who will travel.

If you change **Requested For**, [!INCLUDE [prod_short](../includes/prod_short.md)] asks whether to replace the traveler added for the previous expense user.

The **Expected End Date** can't be earlier than the **Expected Start Date**. The **Total Expected Amount** can't be less than the total amount on the lines.

### Add estimated cost lines

On the **Lines** FastTab, add one or more cost estimates. Use the following fields.

| Field | Description |
| --- | --- |
| **Type** | Select **Category** for an estimate associated with a specific expense category. Select **Lump Sum** for an overall estimate that isn't assigned to a category. |
| **Expense Category** | Select an active expense category. This field is available only when **Type** is **Category**. |
| **Description** | Describe the estimated cost. |
| **Currency Code** | Specify the currency for the estimate. When you change the currency on an open request, the current exchange rate is used to calculate the local-currency amount. |
| **Amount** | Enter the expected amount in the selected currency. |
| **Amount (LCY)** | Shows the expected amount converted to local currency. |
| **G/L Account No.** | Specify the account when your organization's posting setup requires one for the estimate. |

## Submit and track a travel request

Select **Release** when the request is ready. The request changes from **Open** to **Submitted** and is locked for editing. Before submission, the request must have:

- A **Requested For** expense user
- An **Expected Start Date** and **Expected End Date**
- **Travel Policy Acknowledgment** turned on
- At least one traveler
- An **Expense Location**, **Actual Start Date and Time**, and **Actual End Date and Time** if **Per Diem Included** is turned on

For per diem requests, the location must have a rule for an active per diem category. Before release, [!INCLUDE [prod_short](../includes/prod_short.md)] also checks that a matching rule is effective on the date in **Actual Start Date and Time**.

When Expense Agent is disabled, submission automatically changes the request to **Approved** because no Expense Agent approver is available. When Expense Agent is enabled, the request remains **Submitted** until the configured approver decision is processed. Travel request approval doesn't use standard [!INCLUDE [prod_short](../includes/prod_short.md)] workflow templates.

Travel requests use these statuses.

| Status | Description |
| --- | --- |
| **Open** | The request is being prepared and can be edited. |
| **Submitted** | The request was submitted and is locked for editing. |
| **Approved** | The request can be linked to an expense report. |
| **Rejected** | The request wasn't approved. |
| **Closed** | The request is no longer available for new spending or posting linked expense reports. |

You can reopen a **Submitted**, **Approved**, or **Rejected** request if no spending has been posted for it. You can't reopen a **Closed** request or a request that has posted spending.

## Link a travel request to an expense report

On an expense report, select an approved request in **Travel Request No.** The expense user on the report must be a traveler on the request. You can only link refundable expense lines. Use the **Travel Request** action on the report or line to open the related request.

The Expense Agent travel request workflow creates linked expense reports in [!INCLUDE [prod_short](../includes/prod_short.md)] on approval. Employees still review and submit their actual expenses for a separate approval.

If **Per Diem Included** is turned on, each newly created report receives one per diem line. The line uses the request's **Expense Location**, **Actual Start Date and Time**, and **Actual End Date and Time**. The expense date is the date in **Actual Start Date and Time**. Business Central calculates daily per diem entries and the total amount using the applicable rule and calculation settings. Reports that already exist aren't changed.

When you assign a request to a refundable expense amount, [!INCLUDE [prod_short](../includes/prod_short.md)] compares the new refundable amount plus previously posted spending with the request's total expected amount in local currency. If the total is exceeded, the user assigning the request receives a nonblocking notification. Processing can continue.

Learn more in [Create and submit expense reports](expense-management-submit-report.md).

## Close a travel request and review posted spending

Select **Close** when the request should no longer be used. You can also mark a request to close when the linked expense report is posted. In that case, posting changes an approved request to **Closed** and records the closing document number.

> [!IMPORTANT]
> Keep a shared travel request **Approved** until all travelers' linked expense reports are posted. Closing the request prevents posting reports that are already linked to it. A closed request can't be reopened.

When you link a request with multiple travelers to an expense report or line, [!INCLUDE[prod_short](../includes/prod_short.md)] doesn't offer to close it during posting and leaves the close-on-posting option turned off.

Posting linked expenses creates the relationship between the travel request and the G/L entries. Use **Posted to G/L** to review posted relationships. **Posting preview** shows the same relationship as **Posted to G/L Preview**. These pages include the G/L account, posting date, document number, and amount.

Use **Total Spent Amount (LCY)** to review posted spending and **Remaining Amount (LCY)** to compare it with the total expected amount in local currency.

## Related information

[Manage employee expenses](expense-management-overview.md)

[Plan and submit travel requests in Expense Agent](expense-agent-travel-requests.md)

[Set up expense management](expense-management-setup.md)

[Create and submit expense reports](expense-management-submit-report.md)

[Post expense reports](expense-management-post-reports.md)

[!INCLUDE[footer-include](../includes/footer-banner.md)]

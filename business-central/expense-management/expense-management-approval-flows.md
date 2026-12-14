---
title: Expense Report Approval Flows and Statuses
description: Understand expense report statuses and the actions that move reports through preparation, approval, correction, and posting in Business Central.
author: jswymer
ms.topic: concept-article
ms.date: 12/03/2026
ms.author: jswymer
ms.service: dynamics-365-business-central
ms.reviewer: solsen
ai-usage: ai-assisted
---

<!-- Working draft. Linked from the TOC and related task articles.
Customer intent: As an expense user, approver, or accountant, I want to understand report statuses and transitions so that I know which action comes next.
Before publication, validate the flows in the supported product version and confirm how Processed for Payment and Completed are used. Those enum values exist, but automatic transitions to them weren't established in the inspected implementation.
-->

# Understand expense report approval flows and statuses

An expense report's status tells you where it is in preparation and approval. The next action depends on whether your organization uses Expense Agent, traditional approval, or no approval.

This article explains the statuses in [!INCLUDE[prod_short](../includes/prod_short.md)]. The Expense Agent web and mobile apps use different labels for some of these statuses.

## Identify your approval configuration

| Configuration | Where you submit and approve | Is approval required before posting? |
| --- | --- | --- |
| Expense Agent enabled (recommended) | Submit in the Expense Agent web or mobile app. Approve reports without an interim approver in the app or Business Central. Use Business Central for interim approval. | Yes |
| Expense Agent disabled and **Use traditional approval workflow** turned on | Submit and approve in Business Central. | Yes |
| Expense Agent disabled and **Use traditional approval workflow** turned off | No approval submission is required for reports without lost-receipt declarations. Process those reports in Business Central. | No, unless the report contains a lost-receipt declaration. |

You can't enable Expense Agent and **Use traditional approval workflow** together. The traditional setting is on **Expense Management Setup**, in the **Approval** FastTab. Select **Show more** if the setting isn't visible.

Reports containing lost-receipt declarations must be **Approved** before posting, regardless of these settings. If both approval options are off, ask your administrator to configure an approval flow before processing such a report. Learn more in [Review replacement proof for a lost receipt](expense-management-approve-reports.md#review-replacement-proof-for-a-lost-receipt).

For approver account requirements and assignments in either approval flow, learn more in [Set up expense approvers](expense-management-users-teams.md#set-up-expense-approvers).

## Understand report statuses before posting

Posting creates a posted expense report and accounting entries, and removes the unposted report. It doesn't mean that an employee receives reimbursement. **Post** is an action, not a report status.

| Status | Meaning | What comes next |
| --- | --- | --- |
| **Open** | The report is being prepared. You can add or remove expenses and make changes that require an open report. | Release the report, or submit it from the Expense Agent web or mobile app. |
| **Released** | The report passed release checks for required information and applicable rules. Release doesn't submit or approve the report. | Submit for approval if approval is required. Otherwise, post the report. Reopen it if you need to make changes that require **Open** status. |
| **Pending Approval** | The report is submitted and is waiting for its current approver. | The current approver approves or rejects the report. |
| **Interim Approved** | The interim approver approved the report. Final approval is still required. | The final approver approves or rejects the report. |
| **Approved** | Required report approval is complete. | Complete any remaining posting checks, such as VAT reclaim review, and post the report. |
| **Rejected** | An approver rejected the report. | Reopen for correction and resubmit, or use the traditional workflow's reconsideration action where available. |

## Process reports without approval

This flow applies only when Expense Agent is disabled, **Use traditional approval workflow** is turned off, and the report doesn't contain a lost-receipt declaration.

| Starting status | Action | Result |
| --- | --- | --- |
| **Open** | **Release** in Business Central | **Released** |
| **Released** | **Post** in Business Central | A posted report and accounting entries |

You can also post an **Open** report directly. Business Central releases it as part of posting. Required information, applicable rules, and posting checks still apply.

The report doesn't need to pass through **Pending Approval**, **Interim Approved**, or **Approved**.

## Use traditional approval in Business Central

This flow applies when Expense Agent is disabled and **Use traditional approval workflow** is turned on.

Learn more in [Set up approval workflows](expense-management-setup.md#set-up-approval-workflows).

| Starting status | Action | Result |
| --- | --- | --- |
| **Open** | **Release** on the **Expense Report** card | **Released** |
| **Released** | **Submit** on the **Expense Report** card | **Pending Approval** |
| **Pending Approval** | The assigned approver selects **Approve** on the **Manager Expense Report** card. | **Approved** |
| **Approved** | **Post** in Business Central | A posted report and accounting entries |

On the **Expense Report** card, **Submit** is available only for a **Released** report. The action is shown only when the traditional approval workflow is enabled.

Learn more in [Review and approve expense reports](expense-management-approve-reports.md).

## Use Expense Agent without interim approval

This flow applies when Expense Agent is enabled and no interim approver is assigned to the report.

Learn more in [Set up Expense Agent](expense-agent-configuration-page.md).

| Starting status in Business Central | Action | Result in Business Central |
| --- | --- | --- |
| **Open** or **Released** | Submit the report in the Expense Agent web or mobile app. | **Pending Approval** |
| **Pending Approval** | The assigned approver selects **Approve** in the app or Business Central. | **Approved** |
| **Approved** | **Post** in Business Central | A posted report and accounting entries |

Submission from either app performs release checks before requesting approval. An **Open** report passes through **Released** as part of submission, so you don't need a separate release action in either app.

With Expense Agent enabled, the traditional **Submit** action isn't shown on the Business Central **Expense Report** card. Use the web or mobile app to submit the report.

Learn more in [Approve or send back expense reports and travel requests](expense-agent-approve-reports.md).

## Add an interim approval stage

With Expense Agent enabled, you can assign one interim approver to an individual report in Business Central. Assignment isn't part of enabling Expense Agent.

| Starting status | Action | Result |
| --- | --- | --- |
| **Open** | **Release** | **Released** |
| **Released** | **Assign Interim Approver** on the **Expense Report** card | The report stays **Released**. Approval hasn't started. |
| **Released** | Submit the report from the Expense Agent web or mobile app. | **Pending Approval**, assigned to the interim approver |
| **Pending Approval** | The interim approver selects **Approve**. | **Interim Approved**, assigned to the final approver |
| **Interim Approved** | The final approver selects **Approve**. | **Approved** |
| **Approved** | **Post** | A posted report and accounting entries |

You can also assign an interim approver after submission while the report is **Pending Approval**. You can't assign one while the report is **Open**, **Interim Approved**, or **Approved**.

The interim approver must differ from the expense user and final approver and meet the approval account requirements. Assign interim approvers and complete both approval stages in Business Central. The web and mobile apps don't support the complete interim approval flow.

Learn more in [Assign an interim approver](expense-management-approve-reports.md#assign-an-interim-approver).

## Correct reports or reconsider approval decisions

Reopening for editing and reopening for another approval decision have different results.

| Scenario | Action | Result |
| --- | --- | --- |
| Change a **Released** report before submission | **Reopen** in Business Central | **Open** |
| Reject a report awaiting approval | The current approver selects **Reject** in Business Central. | **Rejected** |
| Return a report without an interim approver from the web app | The approver selects **Send back** and enters a comment. | The report is rejected and reopened. Its Business Central status is **Open**, shown as **Draft** in the app. |
| Recall a submitted report in the traditional workflow | **Reopen Submitted**, where available | **Open** |
| Reopen a rejected report for editing in Business Central | **Reopen** | **Open** |
| Reconsider an **Approved** or **Rejected** report in the traditional workflow | An authorized approver selects **Reopen Approved** on the **Manager Expense Report** card. | **Pending Approval**, not **Open** |

After you correct an **Open** report, release and submit it again through the applicable flow. A report that requires approval must complete approval again before posting. An assigned interim approver is used again if still eligible.

Learn more in [Reject an expense report](expense-management-approve-reports.md#reject-an-expense-report) and [Reopen an approved or rejected report](expense-management-approve-reports.md#reopen-an-approved-or-rejected-report).

## Compare Business Central and app statuses

The Expense Agent web and mobile apps share report status mappings. They don't display every Business Central status as a separate label. The mobile **Submitted** page uses **Awaiting approval** for reports that have the app's **Submitted** status.

| Business Central report status | App label | What the expense user can do next |
| --- | --- | --- |
| **Open** | **Draft** | Review and edit the report, and then submit it. |
| **Released** | **Submitted**, or **Awaiting approval** in the mobile submitted-report overview | Check the status in Business Central if you need to confirm that approval was requested. |
| **Pending Approval** | **Submitted**, or **Awaiting approval** in the mobile submitted-report overview | Wait for the assigned approver's decision. |
| **Approved** | **Approved** | No further report approval is required. Accounting staff complete posting and reimbursement processing in Business Central. |
| **Rejected** | **Rejected** | The report must be reopened for editing before correction and resubmission. When an approver uses **Send back** in the app, the report is also reopened and appears as **Draft**. |
| **Processed for Payment** | **Reimbursed** | View the report for reference. In the mobile app, reports with this app status appear in the archive. |

The app's **Submitted** and **Awaiting approval** labels don't distinguish **Released** from **Pending Approval**. Use the Business Central report status when troubleshooting that distinction. A separate **Released** label isn't exposed in either app.

The apps also map the Business Central **Completed** status to **Approved**. These mappings describe how the apps present reports. They don't mean that posting automatically moves a report through **Processed for Payment** and **Completed**, or confirm that a bank payment reached the employee.

**Interim Approved** doesn't have a separate supported app status mapping. Use Business Central to follow and complete interim approval.

### Distinguish navigation from report status

Tabs, filters, and pages aren't additional report statuses. For example, the mobile **Submitted** page includes both reports awaiting approval and approved reports. The desktop **For my approval** filter identifies reports assigned to the signed-in approver; it isn't a status stored on the report.

A returned draft can also show **Needs revision** with the approver's comments. This message tells you why the report needs attention, rather than introducing another Business Central status.

## Related information

[Manage employee expenses](expense-management-overview.md)  
[Create and submit expense reports](expense-management-submit-report.md)  
[Review and approve expense reports](expense-management-approve-reports.md)  
[Approve or send back expense reports and travel requests](expense-agent-approve-reports.md)  
[Post expense reports](expense-management-post-reports.md)  

[!INCLUDE[footer-include](../includes/footer-banner.md)]

---
title: Set Up Expense Users and Teams
description: Learn how to create expense users, link them to employees, and organize them into teams for expense management in Business Central.
author: brentholtorf
ms.topic: how-to
ms.date: 11/19/2026
ms.author: bholtorf
ms.service: dynamics-365-business-central
ms.reviewer: solsen
ms.search.form: 6939, 6948, 6949, 6951, 6990, 7140
ai-usage: ai-assisted
---

# Set up expense users and teams

Before employees can create expenses, they must be set up as expense users in [!INCLUDE[prod_short](../includes/prod_short.md)]. A user with SUPER or admin rights must define which employees become expense users. You can also organize expense users into teams for easier management and reporting.

## Create an expense user

1. [!INCLUDE[open-search](../includes/open-search.md)], enter **Expense Users**, and then choose the related link.
1. Choose **New** to open the **Expense User** card.
1. In the **Employee No.** field, select the employee to link to this expense user.
1. On the linked **Employee Card**, assign the appropriate **Employee Posting Group** to control how the user's expenses are posted to the general ledger.
1. On the **Expense User** card, optionally assign an **Expense Team Code** to add the user to a team. If you assigned an **Expense Team Code** and the user is team manager, turn on the **Team Manager** field.

> [!IMPORTANT]
> Each expense user must be linked to an employee record that has a valid company email address set in the **Company E-Mail** field. The employee posting group can't be empty.

> [!NOTE]
> When an expense user is linked to an employee, the user inherits the employee’s posting groups and assigned dimensions.

> [!NOTE]
> Only one team manager is allowed per expense team.

## Import expense users from Microsoft Entra ID

Instead of creating users one by one, you can import them from your Microsoft Entra tenant.

1. Open the **Expense Users** page.
1. Choose **More options** > **Import expense users**.
1. If the **Import Expense Users** dialog appears, choose whether to turn on **Create Employee for Expense Users**. Select an **Employee Template Code** if a template is required.
1. Confirm the import.

The import uses Microsoft Entra member users, not guest users. If an imported user's email matches an employee's **Company E-Mail**, [!INCLUDE[prod_short](../includes/prod_short.md)] links that employee automatically.

The employee creation options appear when **Create Employees for Expense Users** is turned on in expense management setup and employee templates are supported. If you select employee creation during import, employees are created for users who have a name and email address but no linked employee.

After importing, review the **Employee No.** links and complete any missing links. On each linked **Employee Card**, verify the **Company E-Mail** and **Employee Posting Group**.

### Create employees for existing expense users

You can also create or link employees after importing expense users. Turn on **Create Employees for Expense Users** on the **Expense Management Setup** page to make the action available.

1. On **Expense Users**, select the expense users to process.
1. Choose **Create employee**.
1. Select an employee template if prompted.
1. Review the resulting **Employee No.** links and verify the posting setup on the linked employee records.

The action processes selected users who have a name and email address but no linked employee. It links an existing employee with a matching **Company E-Mail**, or creates an employee if no match exists.

## Set up expense approvers

If your organization uses Expense Agent or the approval workflow, you must define who can approve expense reports.

1. Open the **Expense User Card** for the user who should act as an approver.
1. Check that the expense user's **E-mail** matches the **Authentication Email** on their [!INCLUDE[prod_short](../includes/prod_short.md)] **User Card**.
1. Turn on the **Can Approve** toggle.
1. The **Can approve for these expense users** FastTab displays. Add the expense users that this approver is responsible for.

> [!NOTE]
> An expense user can act as an approver only if their email matches the **Authentication Email** on the **User Card** page. Approvers must have a [!INCLUDE [prod_short](../includes/prod_short.md)] license.

Each approver has a list of users they can approve, subject to approval authority and any active alternate coverage. When Expense Agent is enabled, a report can also have one interim approver who approves before the final approver. You can assign the interim approver before submission on a **Released** report or while the report is **Pending Approval**. The interim approver must have **Can Approve** turned on and a linked user account for approvals, just like a final approver. Assign the interim approver on the **Expense Report** card in [!INCLUDE[prod_short](../includes/prod_short.md)], not on the **Expense User Card**. Complete both approval stages in [!INCLUDE[prod_short](../includes/prod_short.md)]. Learn more in [Assign an interim approver](expense-management-approve-reports.md#assign-an-interim-approver).

You can also view and edit all approval relationships on the **Expense Approval Setup** page.

### Set approval limits

For Expense Agent approvals, use the **Approval Information** FastTab on the approver's **Expense User** card to control final approval authority. Turning on **Can Approve** initially turns on **Unlimited Approval**. To set a monetary limit, turn off **Unlimited Approval**, and then enter **Approval Limit (LCY)**.

When a report is submitted, [!INCLUDE[prod_short](../includes/prod_short.md)] compares its total amount in local currency with the approver's limit. If the amount exceeds the limit, approval follows the configured approver chain until an approver has enough authority. An unlimited default approver can provide a fallback. A missing or circular route to an approver with enough authority prevents submission.

If the report owner is an eligible approver and the amount is within their own authority, the report can be routed to them even when another approver is configured. The owner must still approve the report. Submission doesn't automatically approve it.

An interim approver's monetary limit doesn't restrict the interim review. Final approval is still required.

## Set up alternate approvers

For Expense Agent approvals, configure an alternate approver to cover a primary approver's absence. Both expense users must have **Can Approve** turned on and a linked user account for approvals.

1. Open the primary approver's **Expense User** card.
1. Select **Alternate Approvers**.
1. In **Alternate Approver No.**, select a different eligible approver.
1. Enter **Effective Start Date**.
1. Enter **Effective End Date**, or leave it blank for ongoing coverage.

Coverage dates for the same primary approver can't overlap. Coverage is evaluated using the Business Central work date and is considered when a report is submitted.

> [!IMPORTANT]
> A final approver's assigned alternate can approve a report even if the amount exceeds the alternate's own **Approval Limit (LCY)**. Select alternates according to your organization's approval controls.

### Update reports that are already awaiting approval

Changing coverage doesn't by itself reassign every waiting report. Run **Delegate Expense Approval Request** to apply current coverage to reports with the **Pending Approval** or **Interim Approved** status.

1. [!INCLUDE[open-search](../includes/open-search.md)], enter **Delegate Expense Approval Request**, and then select the related link.
1. Set filters for the reports or approvers to process.
1. Run the report.

The processing report updates eligible final and interim assignments. When coverage has ended, it can restore the primary approver if that approver is still eligible. An alternate can't take a conflicting role on the same report, such as acting as both the interim and final approver.

## Organize expense users into teams

Expense teams let you group users for reporting and management purposes. Each team can have one team manager. Defining teams simplifies classification and approval structures.

1. [!INCLUDE[open-search](../includes/open-search.md)], enter **Expense Teams**, and then choose the related link.
1. Choose **New** to create a team.
1. Enter a code and description for the team.
1. To add expense users to the team, select the number in the **Number of Team Members** field to open the **Expense Users** page. The page is filtered to show only members of the selected team. Choose **New** to add members to the team.

## Next steps

[Set up expense categories, rules, and policies](expense-management-categories-rules.md)

## Related information

[Set up expense management](expense-management-setup.md)  
[Manage employee expenses](expense-management-overview.md)  

[!INCLUDE[footer-include](../includes/footer-banner.md)]

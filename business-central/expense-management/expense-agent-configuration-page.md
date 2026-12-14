---
title: Set Up Expense Agent in Business Central
description: Learn how to set up Expense Agent to automate expense tracking, processing, policy evaluation, and approval workflows in Business Central.
author: jswymer
ms.topic: how-to
ms.date: 12/03/2026
ms.author: jswymer
ms.reviewer: jswymer
ai-usage: ai-assisted
ms.update-cycle: 180-days
ms.collection:
  - bap-ai-copilot
---

# Set up Expense Agent

[!INCLUDE [online_only](../includes/online_only.md)]

Expense Agent helps automate expense tracking, processing, and approval workflows in Business Central. After you set it up, employees can submit expenses through email or the Expense Agent web app, and the agent creates expense reports and applies configured rules automatically.

## Choose your setup path

Use these pages for different parts of setup:

- **Assisted setup (recommended)**: Use **Configure Expense Agent** for guided setup and validation checks. Configure activation, receipt submission, communication, project tracking, and AI-assisted policy evaluation, as described in this article.
- **Manual setup (advanced)**: Use **Expense Management Setup** to configure accounting defaults, expense rules, numbering, and other expense management settings. This page doesn't replace assisted setup for agent-specific settings. Learn more in [Access expense management setup](expense-management-setup.md#access-expense-management-setup).

For most organizations, assisted setup is the best way to get started quickly.

> [!NOTE]
> Assisted setup is the best way to start quickly, but in a case you have complex policies, we recommend review all setup areas later to eventually adjust your setup to achieve maximum of the agent capabilities.  

## Prerequisites

Before you set up the Expense Agent, make sure the following prerequisites are met:

- The Business Central environment is a country or region version supported by the Expense Agent as listed in [Feature availability by country/region and language](../copilot-agents-region-language-availability.md#feature-availability-by-countryregion-and-language).

- You have one of the following permission configurations:

  - The **SUPER** permission set.
  - All of the following permission sets:

    - **AGENT - ADMIN**
    - **EXPENSE MGMT. ADMIN**
    - **EXPENSE AGENT**
    - **SECURITY**

  The permission sets must be assigned to the company you're configuring or to all companies. Equivalent object permissions don't satisfy this prerequisite. When you activate Expense Agent, Business Central manages the agent's Microsoft Entra application and company-specific permissions.

- A mailbox is available if you want employees to submit receipts by email. Configure an account separately under **Communication** for outgoing messages.
  
  The mailbox must be a Microsoft 365 **user mailbox** or **shared mailbox** in your organization. Learn more in [Set up email](../admin-how-setup-email.md).

  > [!IMPORTANT]  
  > You need **Read and manage (Full Access)** permission on the shared mailbox. Learn more in [Use the Exchange admin center to edit shared mailbox delegation](/microsoft-365/admin/email/create-a-shared-mailbox#use-the-eac-to-edit-shared-mailbox-delegation).

- Number series, payment methods, and posting groups for expenses are configured (optional).  

  You can apply default values during assisted setup. Business Central then creates these records for you.

- Billing for agent capabilities is set up in Business Central admin center.

  Expense Agent uses Microsoft Copilot Studio messages when activated, which your company is charged for. Learn more in [Manage consumption-based billing](/dynamics365/business-central/dev-itpro/administration/tenant-admin-center-manage-consumption-billing).

- The **Expense Agent** capability is enabled on the **Copilot & Agent Capabilities** page.  

  The capability is enabled if the ![Shows the Expense Agent icon when it's not configured](../media/expense-agent-unconfigured-icon-small.png) **Expense Agent** icon appears in the upper-right corner of the role center.  
  Learn more in [Configure Copilot and agent capabilities](../enable-ai.md).

## Configure Expense Agent

Use the **Configure Expense Agent** page to configure and activate the agent.
The page guides you through agent setup. You configure submission channels, access controls, defaults, and policies, then activate the agent to register incoming expenses.

1. In the upper-right corner of the role center, select the ![Shows the Expense Agent icon in the role center when the agent is not configured](../media/expense-agent-unconfigured-icon-small.png) **Expense Agent** icon, and then select **Activate**.
1. Follow the instructions onscreen to configure how the agent behaves.
1. The configuration options are spread across multiple pages. Use the **Go to next card** (<kbd>Ctrl</kbd>+<kbd>Right arrow</kbd>)and **Go to previous card** (<kbd>Ctrl</kbd>+<kbd>Left  arrow</kbd>) arrows to move between pages.
1. When you finish configuring the options, turn on the **Active** toggle to activate the agent.  
   If you don't want to activate the agent yet, leave the toggle off. You can return to the page to activate the agent later.
1. Select **Update**.

After configuration, the Expense Agent icon indicates the agent’s status:

- ![Shows the Expense Agent icon when the agent is configured and activated](../media/expense-agent-icon-small.png) indicates the agent is ready to process expense submissions.
- ![Shows the Expense Agent icon when the agent is configured but not activated](../media/expense-agent-configured-icon-small.png) indicates the agent is configured but not currently active.

## What the configuration page does

The **Configure Expense Agent** assisted setup guides you through the choices required to prepare the Expense Agent for use in your Business Central environment.

The assisted setup configures the following areas:

- **Access and submission**: Configure receipt submission channels, mailbox account, the default approver, and who can configure the agent or work on behalf of users.

   > [!NOTE]
   > **Enable access via web** is always on and can't be turned off, so registered users can always submit and review expenses through the web app. **Enable sending email with receipts** is optional. If you use a dedicated mailbox for forwarding receipt emails, turn on this option and specify the associated account in the next step.

- **Accounting defaults**: Apply number series, payment methods, posting groups, expense categories, and country/region-specific VAT rates. Some options become locked after defaults are applied.
- **Management defaults**: Apply default expense locations and management rules. Rule defaults depend on locations.

   > [!NOTE]
  > Select links for suggested default account and management settings to review the recommended configuration. The suggested settings explain which setup tasks can be completed automatically and which tasks might require manual adjustment after configuration.

- **Rules and controls**: Configure required receipt numbers, required merchant names, and anti-corruption attestation visibility.
- **Receipts**: Turn on **Allow No Receipt** if users can replace missing original receipts with generated declarations or use category-based receipt exemptions. The setting is off by default. Configure amount limits on expense categories. Learn more in [Allow expenses without an original receipt](expense-management-setup.md#allow-expenses-without-an-original-receipt).
- **Policy compliance**: Configure AI-assisted policy evaluation after submission and pre-submission evaluation options.
- **Communication**: Turn on outgoing email and select an **Account** under **Send mail**. This account is required for welcome emails, approval updates, reimbursement notifications, and open-report reminders. The receipt mailbox isn't used as a fallback sender. Configure reminder frequency and approval notifications as needed. Learn more in [Configure notification settings](expense-management-setup.md#configure-notification-settings).
- **Project tracking**: Configure whether project fields are visible and which projects submitters can see.
- **Mileage and per diem**: Configure the default mileage rate and unit of measure, and per diem calculation options, including partial-day settings. Learn more in [Set up mileage rates for expense management](expense-management-mileage-rate-setup.md).

When you activate the agent, Business Central verifies that all required conditions are met, such as enabled capabilities, correct permissions, and a valid mailbox for email-based expense submission. If any required conditions aren’t met, the assisted setup prompts you to address them before activation completes.

If you deactivate the agent later, Business Central stops processing incoming expenses and disables background processing. Your configuration settings are retained so that you can reactivate the agent without reconfiguring it.

Learn about field-by-field reference and advanced options on the **Expense Management Setup** page in [Set up expense management](expense-management-setup.md).

## After you finish setup

After the Expense Agent is active:

- The agent starts monitoring the configured mailbox for incoming expense submissions.
- Expenses submitted by email or through the Expense Agent web app are processed based on your configuration.
- Expense reports are created automatically and routed according to your rules.
- Reminder notifications are sent based on your notification settings, if enabled.
- Managers and approvers can review and approve expense reports in Business Central and the Expense Agent web app.

You can return to the **Configure Expense Agent** page at any time to update settings, apply other defaults, or deactivate and reactivate the agent.

## After initial setup: Manage access and settings

The following sections cover tasks you typically do after completing the assisted setup, such as adjusting user permissions or changing language settings.

### Manage agent permissions and user access

#### Add agent users

As an administrator, you can specify which users have permission to use or configure the agent. There are two ways to add and configure agent users:

#### [From the assisted setup](#tab/payablesagentconfig)

1. Select ![Shows the Expense Agent icon after configured](../media/expense-agent-icon-small.png) **Expense Agent** > ![Shows the configuration icon for Payables Agent](../media/soa-configure-icon.png) **Configure**.
1. Turn off the **Active** toggle.
1. Select **Manage user access**.
1. On the **Select users that can manage or interact with the Agent** page, you can do the following steps:

   - To add a user, select an empty line, select the **User Name** field, then select the user from the list.
   - To give a user permission to configure Expense Agent, select the **Can configure** check box. <br><br> The **Can configure** setting defines whether a user has access to update the agent configuration (for example, updating the designated mailbox, activating and deactivating the agent, and other settings) or only to work with the agent tasks (for example, reviewing and confirming agent steps).
   - To remove a user's access to the agent, select ![Shows the icon to show more option on a field](../media/show-more-options-icon.png) **Show more options** next to the user name, and then select **Delete**.

#### [From the agent card page](#tab/payablesagentpage)

1. Search (<kbd>Alt</kbd>+<kbd>Q</kbd>) for **Agents**, and then select **EXPENSE AGENT**.
1. Set **Status** to **Disabled** to deactivate the agent.
1. In the **User access** section, do the following steps:

   - To add a user, select an empty line, select the **User Name** field, then select the user from the list.
   - To give a user permission to configure Expense Agent, select the **Can configure** check box.
   - To remove a user's access to the agent, select ![Shows the icon to show more option on a field](../media/show-more-options-icon.png) **Show more options** next to the user name, and then select **Delete**.

---

#### Manage agent's permissions to objects, data, and UI elements

Expense Agent has a user account in Business Central, similar to other users. To edit this account, search for and open the **Agents** page, and then select **EXPENSE AGENT** to open the agent card page.

The **Agent Permission Sets** section lists all the permission sets currently assigned to the agent. By default, the Expense Agent has the **EXPENSE AGENT** permission set. This set restricts access to only the objects, data, and UI elements (such as pages, fields, and actions) necessary for processing employee expenses.

You can't modify the **EXPENSE AGENT** permission set directly, because it's a system permissions set. However, you can create a copy, modify the copy to suit your needs, then add it to the **Agent Permission Sets** section, along with any other permission sets.

Before you can add or delete permission sets applied to the agent, change the **State** to **Disabled**. When you're done making changes, set it back to **Enabled**.

### Change agent language, regional, and other settings

[!INCLUDE[expense-agent-language-support](../includes/expense-agent-geo-language-support.md)]

1. Search (<kbd>Alt</kbd>+<kbd>Q</kbd>) for **Agents**, and then select **EXPENSE AGENT**.
1. Select **Agent User Settings** and set the following fields:

   |Field|Description|
   |-|-|
   |Profile|Specifies the role that defines the agent's home page with links to the most common tasks.|
   |Region|Specifies the regional format used by the agent for dates, times, and numbers in outgoing emails and task details.|
   |Language|Specifies the language the agent uses for generated text in:<ul><li>Outgoing email messages to employees. If an employee card has a language specified, the agent uses that language instead of the default.</li><li>Task details and descriptions in the agent **Tasks** page and log.</li></ul> |
   |Time zone|Specifies the time zone used by the agent when displaying and processing date and time in tasks details.|

## Troubleshooting

Learn more in [Troubleshoot common issues in Expense Agent](expense-agent-troubleshoot.md) about setup, processing, and user issues.

## Next steps

- [Upload receipts and create expenses in Expense Agent](expense-agent-upload-receipts.md)  
- [Expense Agent overview](expense-agent-overview.md)  

## Related information

[Set up email](../admin-how-setup-email.md)  
[Use the Exchange admin center to edit shared mailbox delegation](/microsoft-365/admin/email/create-a-shared-mailbox#use-the-eac-to-edit-shared-mailbox-delegation)  
[Configure Copilot and agent capabilities](../enable-ai.md)  
[Assign permissions to users and groups](../ui-define-granular-permissions.md)  
[Troubleshoot common issues in Expense Agent](expense-agent-troubleshoot.md)  

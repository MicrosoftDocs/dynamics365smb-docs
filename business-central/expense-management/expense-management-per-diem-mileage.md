---
title: Set Up Per Diem and Mileage Allowances
description: Learn how to configure per diem rates, mileage reimbursement, partial day rules, and meal reductions for expense management in Business Central.
author: brentholtorf
ms.topic: how-to
ms.date: 11/19/2026
ms.author: bholtorf
ms.service: dynamics-365-business-central
ms.reviewer: solsen
ms.search.form: Primary_6974, 6996, 7128
ai-usage: ai-assisted
---

# Set up per diem and mileage allowances

Organizations that reimburse travel expenses often use standard rates such as per diem for meals and lodging, and mileage rates for the use of private vehicles for business travel. This article explains how to configure these allowances in [!INCLUDE[prod_short](../includes/prod_short.md)].  

## Configure mileage

Set the default distance unit and fallback mileage rate on the **Expense Agent Setup** page. You can also define effective-dated rates by vehicle type and currency. Learn more in [Set up mileage rates for expense management](expense-management-mileage-rate-setup.md).

### How mileage expenses work for users 

When an expense user creates a mileage expense:

1. They select a mileage category.
1. They enter the starting and ending points as descriptions to clarify the route.
1. If your organization uses vehicle-specific rates, they select a **Vehicle Type**.
1. They enter the value in the **Mileage** field representing the distance.
1. If this expense is for a round trip, they select the **Round Trip** field. Business Central doubles the distance to calculate **Total Mileage**.
1. Business Central multiplies **Total Mileage** by the applicable rate to calculate the reimbursement **Amount**.

## Configure per diems  

Organizations use per diem rates to reimburse employees for daily travel expenses with a fixed amount instead of requiring individual receipts. Learn more about per diem rates in [How per diem expenses work for users](#how-per-diem-expenses-work-for-users).

### Configure per diem rates 

As the standard per-diem calculation depends on location where you are traveling, there are a few prerequisites you need to complete before you start using related to location and rates.  

You first need to have created dedicated locations for all destinations you will use in your expense reports. To do so, follow next steps:

1. [!INCLUDE[open-search](../includes/open-search.md)], enter **Expense Locations**, and then select the related link.
2. Select **New** and set the **Code** and **Description** and in the **Country/Region Code** select the country you want to use.
3. Optionally select the **City** you want to use in combination with the selected **Country/Region Code** and/or enter the applicable **State**.

> [!NOTE]
> **Expense Locations** are used instead of only **Country/Region Codes** because per diem rates can vary within the same country based on local purchasing power. By combining **Country/Region Code** with **City** or **State**, you can define locations more precisely and configure accurate per diem rules for different areas. 

To ensure all required details are defined for each **Expense Location**, you must configure rules that determine how per diem is calculated in [!INCLUDE [prod_short](../includes/prod_short.md)]. These rules are set up in **Expense Management Rules**. Follow these steps:   

1. [!INCLUDE[open-search](../includes/open-search.md)], enter **Expense Management Rules**, and choose the related link. 
2. Select **New** to create a new rule.  
3. In **Expense Category Code**, select the per diem expense type. 
4. Select the **Expense Location** used to determine the per diem rate. 
5. Optionally, specify the **Effective Date** and select a **Currency Code** if the per diem is paid in a different currency than the local one. 
6. Under **Rule Conditions**:   
   1. Select **Daily Rate** as the **Condition Type**. 
   2. Enter the per diem amount in the **Value** field. 

### Configure per diem calculation methods 

Once per diem rates are configured for all locations, you must define how the system calculates full and partial per diem amounts based on applicable company and country-specific standards.  

1. On the **Expense Agent Setup** page, on the **Allowance** FastTab, choose the method in the **Full Per-Diem Calculation** field.

    | Method | Description |
    | --- | --- |
    | **None** | Per diem amounts aren't calculated. When you approve a travel request that includes per diem, the system still creates a per diem line with a zero amount in each new report. |
    | **Full Calendar Day** | A full per diem is granted only if the employee is away for an entire calendar day (midnight to midnight). |
    | **24-hour Rolling Period** | A full per diem is calculated for every 24-hour block starting from the trip's beginning. The last day qualifies if it meets or exceeds the minimum hours. |
    | **Overnight Stay** | A full per diem is granted only if the employee spends a night away from home and the travel time meets or exceeds the minimum hours. |

1. In the **Per Diem Rounding Precision** field, enter a number to control decimal rounding on per diem amounts.
1. In the **Minimum Hours for Per Diem** field, enter the minimum hours of travel required to qualify for a full per diem if this value is less than 24 hours.

### Configure partial day rules 

When travel doesn't cover a full day, partial day rules determine the reimbursement.

1. On the **Expense Agent Setup** page, on the **Allowance** FastTab, in the **Partial Day Rules** field, specify how to handle partial days.

    | Option | Description |
    | --- | --- |
    | **Flat Percentage of Full Rate** | A fixed percentage of the full per diem rate is applied. Use with the **Full Calendar Day** calculation method. |
    | **Based on Eligible Hours** | The partial amount is calculated based on the number of qualifying hours. Use with the **24-hour Rolling Period** or **Overnight Stay** methods. The number of hours must meet or exceed the minimum hours for partial per diem. |

2. In **Min Hours for Partial Per Diem**, enter the minimum hours required to qualify for a partial per diem.
3. In **Percentage For Partial Day**, enter the percentage of the full per diem to pay for partial days (used with the flat percentage option).

#### Configure rounding precision for partial-day per diem

> [!NOTE]
> Problem:
> In some countries, partial-day per diem allowances must be calculated as specific amounts that can't always be represented accurately using a percentage with two decimal places.
> For example, if the full-day per diem allowance is **54 EUR** and the required partial-day allowance is **25 EUR**, the corresponding percentage is 46.296296...%. When configured as 46.30%, the calculated amount becomes 25.002 EUR.
> Depending on the applicable allowance and rounding requirements, the calculated amount might not match the amount required by local regulations.

**Resolution**

Expense Agent supports a configurable **Partial Day Rounding Precision** field that allows you to control how calculated partial-day per diem amounts are rounded.

To configure rounding precision:

1. Open **Expense Agent Setup** in Business Central.
2. Expand the **Allowance** FastTab.
3. In **Percentage for Partial Day**, specify the percentage used to calculate partial-day allowances.
4. In **Partial Day Rounding Precision**, enter the required rounding increment, such as:
   - **0.01** to round to the nearest cent.
   - **0.10** to round to the nearest tenth.
   - **1** to round to the nearest whole unit.
5. Close the setup page to save your changes.

**Example**

With the following configuration:

- Full-day per diem: 54 EUR
- Percentage for Partial Day: 46.30%
- Partial Day Rounding Precision: 1

The calculated partial-day amount is 25.002 EUR, which is rounded to **25 EUR**.

The configured precision applies to partial-day per diem calculations regardless of the country-specific allowance selected from **Expense Management Rules**.

**Important:**
- The setting affects only partial-day per diem calculations.
- The existing **Per Diem Rounding Precision** setting remains unchanged.
- If you leave **Partial Day Rounding Precision** empty, Expense Agent continues using the existing calculation behavior.
- No changes to Expense Management Rules are required.

### Configure meal reductions 

If meals are provided during travel, for example, at a conference, or you had a business lunch with clients, the per diem amount can be reduced.

1. On the **Expense Agent Setup** page, on the **Allowance** FastTab, enter the percentage to deduct when breakfast is provided in the **Reduction for Breakfast %** field.
2. In the **Reduction for Lunch %** field, enter the percentage to deduct when lunch is provided.
3. In the **Reduction for Dinner %** field, enter the percentage to deduct when dinner is provided.

### How per diem expenses work for users

When an expense user creates a per diem expense:

1. They select a per diem category and choose the travel location.
2. They enter the starting and ending dates and times.
3. The system calculates the per diem amount based on the location rates, travel duration, and any meal reductions.
4. The user can choose the **Per Diem** action to view or edit the calculated entries.

The per diem detail view shows one line for each day of the trip with the full daily rate. If meals were provided on specific days (for example, dinner included at a conference), the user can mark those meals on the corresponding day. The system recalculates the per diem for that day by applying the configured reduction percentage. This means some days may have a full per diem while others are reduced.

> [!NOTE]
> If the expense uses a foreign currency, [!INCLUDE [prod_short](../includes/prod_short.md)] automatically converts the per diem amount to the local currency using the configured exchange rate.

### Per diem from approved travel requests

When a travel request with **Per Diem Included** is approved, [!INCLUDE [prod_short](../includes/prod_short.md)] adds one per diem line to each traveler's newly created expense report. Existing reports aren't changed.

To support this process, configure an active expense category with **Expense Detail Required** set to **Per Diem**. Create a rule for that category and the request's **Expense Location**, and add a **Daily Rate** condition. The rule's **Effective Date** must be blank or on or before the date in **Actual Start Date and Time**.

If more than one category qualifies, Business Central selects the first qualifying category in category-code order. Within that category, the latest rule effective on the trip start date determines the daily rate and currency. The request's estimated costs don't determine the per diem amount.

The line inherits the request's location and actual start and end dates and times. Business Central creates the daily per diem entries and calculates the amount using the configured full-day and partial-day methods. If **Full Per-Diem Calculation** is **None**, the line is still created, but its amount is zero.

Approval fails if no qualifying rule exists or the selected rule has no **Daily Rate** condition. Correct the rule setup and try approval again. A request that was awaiting approval remains awaiting approval when this error occurs.

Per diem expenses, like mileage expenses, are exempt from **Receipt No. Mandatory** and **Merchant Name Mandatory**. Rules for these categories can't require a specific merchant. Business Central doesn't treat per diem lines for different travelers on the same travel request as duplicate expenses, but duplicate checks still apply to the same traveler's lines and to lines from different requests.

Learn more in [Manage travel requests](expense-management-travel-requisitions.md).

### Formulas for all calculation models  

Let's define the variables used in the formulas:

- **F** = Full per diem amount  
- **P%** = Percentage for partial day  
- **H** = Hours away  
- **MinFull** = Minimum hours for full per diem  
- **MinPartial** = Minimum hours for partial per diem  
- **B%, L%, D%** = Reductions for breakfast, lunch, dinner  

---

#### Full Calendar Day

- **Full Day**  
  `PerDiem = F − (F × (B% + L% + D%))`  
  Applies only if the trip covers a full calendar day (00:00–24:00).

- **Partial Day (Flat Percentage)**  
  `PerDiem = (F × P%) − (F × (B% + L% + D%))`

---

#### 24-hour Rolling Period

- **Full Day**  
  `PerDiem = F` if `H ≥ MinFull`

- **Partial Day (Based on Hours)**  
  `PerDiem = F × P%` if `MinPartial ≤ H < MinFull`

- **Meal Reductions**  
  `Final = PerDiem − (F × (B% + L% + D%))`

---

#### Overnight Stay

- **Full Day**  
  `PerDiem = F` if overnight stay **AND** `H ≥ MinFull`

- **Partial Day (Based on Hours)**  
  `PerDiem = F × P%` if `MinPartial ≤ H < MinFull`

- **Meal Reductions**  
  Apply the same calculation as above:  
  `Final = PerDiem − (F × (B% + L% + D%))`



Learn more in [Create and manage expenses](expense-management-create-expenses.md).

## Next steps

[Create and manage expenses](expense-management-create-expenses.md)

## Related information

[Set up expense management](expense-management-setup.md)  
[Set up mileage rates for expense management](expense-management-mileage-rate-setup.md)

[Manage employee expenses](expense-management-overview.md)  

[!INCLUDE[footer-include](../includes/footer-banner.md)]

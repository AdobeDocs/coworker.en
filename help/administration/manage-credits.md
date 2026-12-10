---
title: Manage Credits in Coworker
description: Learn how to view credit usage, set monthly credit limits for users, and understand alerts in Adobe CX Enterprise Coworker. Monitor consumption and control spending for your organization.
last-substantial-update: '2026-12-02T00:00:00.000Z'
level: Beginner
role: Admin
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 581cd6ce-99bf-5c0a-91a6-4c785bc9bf93
    internal-label: Admin settings
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
<!--
DRAFT. Sources: product demo transcript and the Monetization PRD (December release).
Remove this comment and all FLAG and TODO comments before commit.

OUT OF SCOPE FOR THIS PAGE (internal, later phases, or hidden at the December release):
rate card and tiers, credits by action, flat 25 credits per prompt, limits for user groups,
agent limits and human-vs-agent split, request-more-credits flow, audit of limit changes,
org-level alerts, runaway-prompt cap, per-user own-usage view. Do not add them until they ship.
-->
# Manage credits in Coworker {#manage-credits}

Use credit management in Adobe CX Enterprise Coworker to see how many credits your organization and each user spend, and to set monthly credit limits for users. Credit limits help you keep Coworker usage within your license.

>[!NOTE]
>
>Credit management is rolling out gradually. If you don't see **[!UICONTROL Credits]** in **[!UICONTROL Admin settings]**, your organization doesn't have it yet.

<!-- FLAG: PRD says the Credits page is shown only to allowlisted orgs (feature flag). Confirm the customer-facing wording of this note. -->

## Before you begin {#before-you-begin}

You must be a Coworker administrator to view credit usage or set credit limits. You don't need an Adobe Experience Platform license to use credit management.

* Your organization must have a Coworker license that includes credits.
* You must be a **[!UICONTROL System Admin]** for your organization or a **[!UICONTROL Product Admin]** of [!DNL Adobe Experience Platform] in [!DNL Adobe Admin Console]. For details, see [Access control for Coworker](./access-control.md#add-coworker-admins).

Users who aren't administrators don't see **[!UICONTROL Admin settings]**.

## How credit management works {#how-credits-work}

Each organization has a total number of license credits for its contract period. Coworker uses credits as people use it. Credit management gives administrators the following controls:

* **Visibility:** See the licensed, consumed, and available credits for your organization, usage over time, and usage for each user.
* **Limits:** Set a monthly credit limit for each user.
* **Alerts:** Users and administrators receive notifications as usage approaches a limit.
* **Enforcement:** When a user reaches a limit, Coworker blocks new prompts from that user until the limit resets or you raise it.

Limits are off by default. Until you set a limit, nothing changes for your users. Credit limits apply to individual users. Limits for user groups aren't available yet.

## Open credit management {#open-credit-management}

1. Open the Coworker experience. For instructions, see [Sign in to Coworker](/help/chat/ui-guide.md#sign-in).
1. Open the profile menu and click **[!UICONTROL Admin settings]**.
1. Click **[!UICONTROL Credits]**.

   The **[!UICONTROL Credits]** page opens with two tabs: **[!UICONTROL Overview]** and **[!UICONTROL Credit usage]**.

   <!-- TODO: Add screenshot of Admin settings with the Credits card highlighted. -->

## View credit usage {#view-credit-usage}

Use the usage view to monitor consumption for your organization and for each user. Usage data refreshes within four hours, so recent activity might not appear yet.

1. [Open credit management](#open-credit-management).

   ![Credits page showing contract usage, usage for the selected period, and usage charts.](./assets/credits-overview.png)

1. Click **[!UICONTROL Overview]**.
1. Select a period type from the first dropdown menu, for example, **[!UICONTROL Month]**.
1. Select a period by using the arrows or the second dropdown menu.

   All dates are in UTC. The page shows the date that the data runs through.

1. Review **[!UICONTROL Contract usage]**, which shows your usage for the whole contract period.

   * A progress bar shows the credits used out of your total contract credits, for example, 3,297 of 40,000 credits used (8%), and the credits remaining.
   * A status indicator shows whether you are within your limit, for example, **[!UICONTROL Within limit]**.
   * The data source (**[!UICONTROL License usage]**) and the date and time of the last update appear below the progress bar.

1. Review the summary cards for the selected period.

   * **[!UICONTROL Contract credits]** shows the credits included in your contract, with the start and end dates of the contract period.
   * **[!UICONTROL Used]** shows the credits used in the selected period, with a comparison to the previous period.
   * **[!UICONTROL Remaining]** shows the credits that remain in your contract, with the daily average usage for the selected period.

   Consumed credits reset on the anniversary of your license start date. Unused credits don't carry over.

1. Review the usage charts.

   * **[!UICONTROL Cumulative usage]** shows the running total of credits used in the selected period.
   * **[!UICONTROL Daily usage]** shows the credits used each day in the selected period. A dashed line shows the daily average.
   * **[!UICONTROL Monthly totals]** shows the credits used in each month of your contract period. Select a month to view it. The first month can cover only part of the month if your contract period starts partway through it.

   <!-- FLAG: Confirm the other period types in the first dropdown menu, whether "Used" compares to the same days of the previous month, and whether the "Within limit" status refers to the contract limit or user limits. -->

1. Click **[!UICONTROL Credit usage]**.
1. Review the table of users.

   The page shows the date that usage resets and the date and time that the limits were last updated. The table has the following columns.

   * **[!UICONTROL User]** shows the name and email address of each user. Click the column heading to sort the table.
   * **[!UICONTROL Credits this month]** shows the credits the user has used this month.
   * **[!UICONTROL Monthly limit]** shows the user's limit, or **[!UICONTROL No limit]** if the user is exempt.
   * **[!UICONTROL % of limit]** shows the percentage of the limit that the user has used, with a progress bar.
   * **[!UICONTROL Status]** shows whether the user is **[!UICONTROL Active]**, **[!UICONTROL Inactive]**, or has reached the limit (**[!UICONTROL Limit reached]**).

   A counter above the table shows how many users are listed, for example, 50 of 126. To find a user, enter a name or email address in **[!UICONTROL Search]**.

   <!-- FLAG: Confirm whether the table can be filtered or exported as a CSV file (PRD V1), and whether the 50 of 126 counter means paging or a loaded subset. Groups aren't in the December release. -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

To go to the limit settings, click **[!UICONTROL Manage limits]** on the **[!UICONTROL Overview]** tab.

<!-- FLAG: Confirm where Manage limits leads. -->

>[!NOTE]
>
>The credits shown in Coworker count only Coworker credits. The AI credits total in [!DNL Adobe Experience Platform] license usage also includes credits from other agents, such as those in [!DNL Adobe Experience Manager]. The two numbers differ for that reason.

## Set monthly credit limits {#set-credit-limits}

Set a monthly credit limit to control how many credits each user can spend. You can set limits for one user, a selection of users, or all users. Limits reset at the start of each calendar month (UTC), independent of your contract period. The **[!UICONTROL Credit usage]** tab shows the date of the next reset.

1. [Open credit management](#open-credit-management).
1. Click **[!UICONTROL Credit usage]**.

   ![Credit usage tab showing the table of users with their monthly limits and the Set limit for all users button.](./assets/credit-usage.png)

   The table lists users and technical (service) accounts that have access to Coworker. Users who are blocked from Coworker aren't eligible and don't receive credits.

   <!-- FLAG: PRD says technical accounts are IMS users, are eligible, and get no special experience in Phase 1. -->

1. Select the users to set a limit for.

   * To select one user, click the edit icon in the row for the user.
   * To select several users, select the checkbox next to each user, and then click **[!UICONTROL Set limit]**. To find users, enter a name or email address in **[!UICONTROL Search]**.
   * To select all users, click **[!UICONTROL Set limit for all users]**.

   <!-- FLAG: The screenshot shows the row edit icon, the row checkboxes, and Set limit for all users, but not the dialog that opens or a Set limit button after you select rows. Confirm the labels and flow for each entry point. -->

1. Choose one of the following options.

   * **[!UICONTROL Suggested limit]:** Coworker calculates a monthly limit for each user. For details, see [How the suggested limit is calculated](#suggested-limit).
   * **[!UICONTROL Custom limit]:** Enter the number of credits that the selected users can spend each month. For example, enter 100 to limit 50 selected users to 100 credits per month each. Enter 0 to let a user open Coworker but block them from submitting prompts.
   * **[!UICONTROL No limit]:** Exempt the selected users from the limit. Their usage is still tracked. Use this option for users who need to explore what Coworker can do, such as executives or administrators.

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels. PRD describes a default rule for all users with an option "Overwrite existing custom limits" (custom limits are kept unless selected), and a 1x to 10x multiplier. Confirm whether these appear in the December UI. -->

1. Review the summary of your selection.
1. Click **[!UICONTROL Apply]**.

   The users list now shows the monthly limit for each selected user. New users get the default limit from their first use, if you set one.

   <!-- TODO: Add screenshot of the limit options and review summary. -->

### How the suggested limit is calculated {#suggested-limit}

The suggested limit divides the credits you have available each month by the number of eligible users, and rounds the result to the nearest 100 credits. Available credits each month are your remaining credits for the current contract period divided by the months left in the contract. Eligible users are users who have access to Coworker and aren't exempt. Coworker recalculates the suggestion when your contract renews.

<!-- FLAG: PRD: (Licensed - Consumed) / months left / eligible users, rounded to ~100. Confirm the UI shows the inputs and the result, and confirm the 1x to 10x multiplier if it ships in December. -->

## Understand alerts and limits {#alerts-and-enforcement}

Coworker notifies users and administrators as usage approaches a monthly limit, and it enforces the limit when a user reaches it. Alerts start only after you set a limit.

| Usage | What users see | What administrators receive |
| --- | --- | --- |
| 80% or 90% of the limit | A warning above the prompt bar and a notification, once per threshold each month. | When the first user in your organization reaches 80%, administrators receive one immediate notification. Later users appear in a weekly summary. |
| 100% of the limit | New prompts are blocked. The prompt bar is disabled, and a message shows who to contact. | The weekly summary includes users who reached their limit. |

Keep the following in mind:

* A prompt that has already started always finishes, even if it takes the user past the limit. Coworker checks the limit before each prompt starts.
* A block can take effect up to 20 minutes after a user crosses their limit.
* The weekly summary is sent on Monday at 09:00 UTC. It shows the number of users at 80% or more of their limit and the number at 100%, with no individual names. You can't change the day or time.
* Notifications go to the channels each person selected in their notification preferences. Users and administrators don't receive a dedicated email.
* Alerts at the organization level, for example when your whole organization reaches 80% of its licensed credits, aren't available yet.

<!-- FLAG: PRD A4 and E1. Confirm the blocked-user message text (PRD: under review), and that the Monday 09:00 UTC default is customer-facing. -->

When a user is blocked, they can open a dialog that lists your organization's administrators with their names and email addresses. To let the user continue, [raise or remove their monthly limit](#set-credit-limits).

<!-- FLAG: Confirm that raising or removing the limit takes effect immediately (PRD notes up to 20 minutes of lead time for enforcement). -->

## More help on this topic {#more-help}

* [Access control for Coworker](./access-control.md)
* [Audit Coworker events](./audit.md)

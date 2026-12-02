---
title: Manage Credits in Coworker
description: Learn how to view credit usage and set monthly credit limits for users in Adobe CX Enterprise Coworker. Monitor consumption and control spending for your organization.
last-substantial-update: '2026-12-02T00:00:00.000Z'
level: Beginner
role: Admin
hide: true
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
<!--
DRAFT. Source: product demo transcript (credit management, December release). The
requirements wiki was not available, so every FLAG below needs product confirmation
before this page is published. Remove this comment and all FLAG comments before commit.

OUT OF SCOPE FOR THIS PAGE (stated in the demo as January or later): credits by action,
the new rate card, limits for user groups, and limits for autonomous agents. Do not add
them until they ship.
-->
# Manage credits in Coworker {#manage-credits}

Use credit management in Adobe CX Enterprise Coworker to see how many credits your organization and each user spend, and to set monthly credit limits for users. Credit limits help you keep Coworker usage within your license.

<!-- FLAG: Confirm whether credit management is rolling out progressively like Access control and Audit. If so, add the standard [!NOTE] about not seeing the feature yet. -->

## Before you begin {#before-you-begin}

You must be a Coworker administrator to view credit usage or set credit limits.

* Your organization must have a Coworker license that includes credits.
* You must be a **[!UICONTROL System Admin]** for your organization or a **[!UICONTROL Product Admin]** of [!DNL Adobe Experience Platform] in [!DNL Adobe Admin Console]. For details, see [Access control for Coworker](./access-control.md#add-coworker-admins).

<!-- FLAG: Confirm the required administrator role. Role text is copied from Access control and is not confirmed for credit management. -->

## How credit management works {#how-credits-work}

Each organization has a total number of license credits for its contract period. Coworker uses credits as people use it. Credit management gives administrators the following controls:

* **Visibility:** See the total, used, and remaining credits for your organization, usage over time, and usage for each user.
* **Limits:** Set a monthly credit limit for each user.
* **Alerts:** Administrators and users receive notifications as usage approaches a limit.
* **Enforcement:** When a user reaches a limit, Coworker stops processing that user's requests until the limit resets.

Credit limits apply to individual users. Limits for user groups aren't available yet.

## Open credit management {#open-credit-management}

1. Open the Coworker experience. For instructions, see [Sign in to Coworker](/help/chat/ui-guide.md#sign-in).
1. Open the profile menu and select **[!UICONTROL Admin settings]**.
1. Select **[!UICONTROL Credit management]**.

   <!-- TODO: Add screenshot of Admin settings with the credit management card highlighted. -->

<!-- FLAG: Confirm the exact card and page name ("Credit management"), and whether the page has separate tabs for usage and limits. -->

## View credit usage {#view-credit-usage}

Use the usage view to monitor consumption for your organization and for each user.

1. Open credit management. For instructions, see [Open credit management](#open-credit-management).
1. Review the organization summary, which shows:

   * **Total license credits:** The credits included in your license.
   * **Contract period:** The dates that the license credits cover.
   * **Credits used:** The credits your organization has used.
   * **Remaining credits:** The credits that are still available.

   <!-- FLAG: Confirm the exact labels for these four values. -->

1. Review credit usage over time. You can view daily usage, monthly usage, and cumulative usage by month.

   <!-- FLAG: The demo org had no data, so the charts weren't shown. Confirm chart names and the default view. -->

1. Review the table of users to see how many credits each user has spent.

   <!-- FLAG: Confirm table columns, and whether the table includes technical accounts (service accounts). -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

## Set monthly credit limits {#set-credit-limits}

Set a monthly credit limit to control how many credits each user can spend. You can set limits for one user, a selection of users, or everyone listed.

1. Open credit management. For instructions, see [Open credit management](#open-credit-management).
1. Open the list of users.

   The list includes users and technical (service) accounts.

   <!-- FLAG: Confirm the name of the control or tab for limits, and the entity types listed. -->

1. Select one or more users. If your organization has many users, use search or filters to find them.
1. Select **[!UICONTROL Set limit]**, and then choose one of the following options:

   * **[!UICONTROL Suggested limit]:** Coworker calculates a monthly limit for each user. The calculation divides your remaining credits by the number of months left in your contract, and then by the total number of users.
   * **[!UICONTROL Custom limit]:** Enter the number of credits that the selected users can spend each month. For example, enter 100 to limit 50 selected users to 100 credits per month each.
   * **[!UICONTROL No limit]:** Allow the selected users to spend credits without a monthly limit. Use this option for users who need to explore what Coworker can do.

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels before publishing. -->

1. Review the summary of your selection.
1. Select **[!UICONTROL Apply]**.

   The users list shows the monthly limit for each selected user.

   <!-- TODO: Add screenshot of the limit options and review summary. -->

## Understand alerts and limits {#alerts-and-enforcement}

Coworker notifies administrators and users as usage approaches a monthly limit, and it enforces the limit when a user reaches it.

| Usage | What happens |
| --- | --- |
| 80% or 90% of the limit | Administrators receive a notification that users are approaching their limits. Users see an alert in Coworker. |
| 100% of the limit | The user's capacity is exhausted. Coworker shows a message in chat that the limit is reached and when it resets. |

<!-- FLAG: Confirm the thresholds for administrator notifications (80% shown in the demo) and for user alerts (80% and 90% shown), how administrators receive notifications (in product, email, or both), and when limits reset (the transcript is unclear: "reset on the next [cycle?]"). -->

To let a user continue after they reach a limit, [raise or remove their monthly limit](#set-credit-limits).

<!-- FLAG: Confirm that raising or removing the limit takes effect immediately and restores access. -->

## More help on this topic {#more-help}

* [Access control for Coworker](./access-control.md)
* [Audit Coworker events](./audit.md)

---
title: Create an audience with SQL in Coworker
description: Learn how to define and size a SQL audience in Coworker, confirm a Data Distiller build, and schedule audience refreshes.
keywords: Coworker, Create Audience, SQL, Data Distiller, audience refresh
solution: Experience Platform,Real-Time Customer Data Platform,CX Enterprise
---
# Create an audience with SQL in Coworker

>[!AVAILABILITY]
>
>Create Audience is available in limited capacity until February 1, 2027. If you need access before then, contact your account team.

To create an Adobe Experience Platform audience from your Data Distiller datasets, use Create Audience in Adobe CX Enterprise Coworker. Describe the membership criteria or supply SQL, review the membership filter and estimated count, then confirm the Data Distiller `CREATE AUDIENCE` build.

After the build, you can check the result and optionally authorize a recurring refresh schedule.

## Prerequisites {#prerequisites}

Before you create an audience, confirm the following:

- Your organization must have both a Data Distiller entitlement and access to SQL audience creation in Coworker.
- The fields you use to define audience membership must be present in one or more data lake datasets you can query with Query Service. A field available only in Real-Time Customer Profile can't be used in the query.
- The `SELECT` output must include the identity as a root-level string column. A nested source field can serve as the identity if the query projects it into a root-level string alias. Coworker casts numeric IDs to string automatically.

## When to use Create Audience {#when-to-use}

Use Create Audience for the following tasks.

### Build complex logic

Use SQL to define membership across datasets and calculations. For example:

- Find customers whose average order value over the last six months is in the top 10% of their region (window functions and percentiles).
- Find customers who bought in category A but never in category B, across two separate transaction datasets (multi-dataset join with an anti-join).
- Find households where two or more members each made a purchase (aggregation across a key that isn't the profile).

### Build audiences from raw data in the data lake

Transaction data imported from enterprise resource planning (ERP) or point-of-sale (POS) systems can help you identify lapsed buyers. To identify store visitors, join store visit data with customer records from your customer relationship management (CRM) system. You can also build audiences based on upcoming dates, such as vehicle owners due for a service appointment or pet owners whose pets are due for treatment within a given date range.

### Keep a recurring audience current

Choose how often to refresh audience membership. For example, refresh daily to identify customers with birthdays in the next seven days or shoppers who abandoned a cart worth more than $100 in the past 48 hours. Refresh monthly to identify loyalty members who dropped a tier that month.

## When not to use Create Audience {#not-a-fit}

Use the table to see which tasks require a different workflow and which you can address by adjusting your query or refresh schedule.

| Need | Why it doesn't fit | Alternative |
| --- | --- | --- |
| Real-time or streaming audiences | Builds are batch and take minutes, not seconds. | Use streaming or edge segmentation in Segment Builder. |
| Edit an existing audience's definition from chat | Coworker can't change an existing definition. | Recreate the audience under a new name. |
| Delete an audience from chat | Deleting audiences isn't available in Coworker. | Delete the audience in the **[!UICONTROL Audiences]** UI. |
| Add members incrementally | Each refresh replaces the full audience membership with the query result. | Write the query to return everyone who should belong to the audience after the refresh. |
| Identity that remains nested in the `SELECT` output | The platform requires a root-level string column in the output. | Project the nested source field into a root-level string alias. Coworker casts numeric IDs to string automatically. |
| Refresh more often than once per hour | Sub-hourly refreshes aren't supported. | Choose a supported cadence, such as daily, weekly, or monthly. |
| Rule-based audiences on Profile attributes | These are created with a separate skill. | Use the rule-based audience creation skill, which works through Segment Builder. |

## Create an audience {#create-an-audience}

Define the membership criteria, review the estimated count, and confirm the build before you check its result.

1. In Coworker, describe the audience you want to create. For example:

   > Create an audience of customers who bought a product in the Dog Food category in the last 90 days but haven't made any purchases in the last 30 days. Use email as the identity.

   Coworker identifies the relevant datasets and asks you to confirm which one you mean if a dataset name is ambiguous. It checks which columns contain data before using them in the query.

   If you already have a `SELECT` statement that defines audience membership, paste it into the conversation instead. Coworker validates its syntax with Query Service.

1. Review the membership filter and estimated count.

   Check that the filter matches your request. If a column used by the filter is sparsely populated, Coworker reports how many rows contain a value. This can help explain a lower count than you expected. If the filter doesn't match your request, ask Coworker to revise it before you continue.

   Coworker validates the SQL syntax with Query Service and uses `DISTINCT` or `GROUP BY` to return one row per identity. It applies the final filter and uses `COUNT(DISTINCT identity)` to estimate how many distinct identities qualify. This estimate does not consume Data Distiller compute hours.

1. Provide the audience details.

    Coworker asks for any required details in the table below that you haven't already provided. You can also specify an existing schema.

   | Detail | Description |
   | --- | --- |
   | Audience name | Start with a letter or underscore. Use only letters, digits, and underscores after the first character. Audience names are unique and case-insensitive across the sandbox. |
   | Primary identity column | The root-level string column in the `SELECT` output that identifies a person, such as email, CRM ID, ECID, phone, or customer ID. For a nested source field, use its output alias. |
   | Identity namespace | Confirm the namespace that matches your identity column, such as Email, ECID, CRMID, Phone, or a custom namespace your organization defined. |
   | Schema (optional) | The title of an existing XDM schema to attach the audience to. If you leave it blank, the platform generates an ad-hoc schema automatically. |

1. Confirm that you want Coworker to create the audience.

   Before you confirm, review the audience name, identity settings, membership filter, and estimated count. If the SQL narrows your criteria, Coworker explains what changed. For example, it might use a different column or approximate a value in your filter. If the change excludes people you intended to include, ask Coworker to revise the filter.

   Creating the audience consumes Data Distiller compute hours. Coworker starts only after you confirm. You approve any recurring refreshes separately.

   For example, Coworker might ask:

   > Create `dog_food_lapsed_90d` with an estimated 12,480 distinct qualifying identities? Creating this audience consumes Data Distiller compute hours and typically takes 5 to 15 minutes, sometimes up to about 30 minutes. Proceed?

   After you confirm, Coworker returns a query ID and creates the audience in the background on a dedicated Data Distiller cluster. You can stay in the conversation while Coworker checks the status or return later and ask, "What happened to my audience request?" Coworker uses the query ID to check the status. You can also submit other audiences for creation while this one runs.

### Step 5: Monitor the build

Coworker submits the build and returns a query ID. The build runs in the background on a dedicated Data Distiller cluster. It typically takes 5 to 15 minutes, sometimes up to about 30 minutes.

While the build runs, you can:

- Wait in the conversation while Coworker checks the status.
- Leave and come back later. Ask something like "What happened to my audience build?" and Coworker resumes from the query ID.
- Submit several audiences at once. They build in parallel.

### Step 6: Review the result

If the build succeeds, Coworker reports the audience name and the ID of the dataset it created. Coworker uses that dataset ID to identify the audience.

To check the audience in the **[!UICONTROL Audiences]** UI, find it by name and filter by the origin **[!UICONTROL Data Distiller]**. Build success alone does not confirm that the audience is ready for activation or journeys.

If the build fails, Coworker relays the platform's error message exactly as returned, explains what to change, and offers to retry. Examples of errors include a column that wasn't found, a duplicate audience name, or an identity column that isn't a string. Coworker doesn't silently resubmit the same failing input.

## Keep an audience updated {#keep-updated}

If scheduled refreshes are enabled for your organization, you can ask Coworker to refresh the audience after the initial build. For example, "Refresh this audience daily at 06:00 UTC." Coworker saves the refresh statement as a Query Service template.

Review the refresh frequency (for example, daily, weekly, or monthly) and the scheduled time in UTC. Each run consumes Data Distiller compute hours and replaces the full audience membership with the current query result. Newly qualifying members are added, and members who no longer qualify are removed.

Coworker asks for separate approval before scheduling refreshes. If you choose a schedule with no end date, confirm that you want it to run until you stop it.

You can ask Coworker to list your schedules, pause a schedule, change its frequency, delete it, or subscribe to failure alerts. Deleting a schedule stops future refreshes. The audience itself remains available.

## Troubleshoot {#troubleshoot}

Use this table to identify and resolve common issues with SQL audiences in Coworker.

| Issue | Cause | What to do |
| --- | --- | --- |
| The estimated count is lower than you expect | Some records might have no value in a column used by the filter. | Check for a warning about missing values. If the filter excludes records you expected to include, ask Coworker to revise it. |
| The build fails with "column not found" | The query references a column that isn't in the dataset. | Update the request or SQL to use a column Coworker confirmed in the data. |
| The build fails with a duplicate audience name | Another audience in the sandbox already uses the name. Names are case-insensitive. | Use a different audience name. |
| The build fails because of the identity column | The identity column isn't a root-level string column in the `SELECT` output. | Project the identity into a root-level string alias in the output, even if the source field is nested. Coworker casts numeric IDs to string automatically. |
| You need to change an audience definition | Coworker can't edit an existing definition. | Recreate the audience under a new name. |
| You need to delete an audience | Coworker doesn't delete audiences. | Delete the audience in the **[!UICONTROL Audiences]** UI. |
| Audience creation or refresh fails to start | Your organization might lack the required Data Distiller entitlement. | Review the error in Coworker. If you're unsure whether your organization has the entitlement, ask your Adobe administrator to verify it. |
| You can't create SQL audiences in Coworker | Your organization might have a Data Distiller entitlement but still need access to SQL audience creation in Coworker. | During the limited release, contact your Adobe account team to request access. |

## Related information {#related-information}

For related Coworker workflows, see the following guides:

- [SQL Data Preparation in Coworker](https://experienceleague.adobe.com/en/docs/cx-enterprise-ai/experience-cloud-ai/agents/sql-data-prep)
- [Execute Query in Coworker](../data-insights/sql-execution.md)

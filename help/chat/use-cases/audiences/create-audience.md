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

- You have a Data Distiller entitlement.
- Create Audience is enabled for your organization. Capability enablement is checked separately from Data Distiller entitlement.
- The data you want to use is in a Data Distiller dataset. Attributes that aren't in a Data Distiller dataset, such as Profile attributes, can't be used in the audience definition.
- The identity column is a root-level string column in the `SELECT` output. A nested source field can serve as the identity if the query projects it into a root-level string alias. Coworker casts numeric IDs to string automatically.

## When to use Create Audience {#when-to-use}

Use Create Audience for the following tasks.

### Build complex logic

Use SQL to define membership across datasets and calculations. For example:

- Find customers whose average order value over the last six months is in the top 10% of their region (window functions and percentiles).
- Find customers who bought in category A but never in category B, across two separate transaction datasets (multi-dataset join with an anti-join).
- Find households where two or more members each made a purchase (aggregation across a key that isn't the profile).

### Build audiences from raw data in the data lake

Use source datasets to define audiences such as the following:

- Lapsed buyers derived from an imported ERP or POS transaction dataset.
- Store visitors from an offline footfall dataset joined to a CRM extract.
- Vehicle owners due for service, based on a service-history dataset.
- Pet owners whose next treatment date falls in a given window.

### Keep a recurring audience current

Refresh audiences whose membership changes over time. For example:

- Customers with a birthday in the next seven days, refreshed daily.
- Loyalty members who dropped a tier this month, refreshed monthly.
- Carts abandoned in the last 48 hours with a value over $100, refreshed daily.

### Move faster from query to audience

Start with SQL or a plain-language request:

- Analysts can supply Data Distiller SQL to create an audience from chat.
- Marketers can describe membership criteria in plain language and review the generated filter before confirming the build.

## When not to use Create Audience {#not-a-fit}

| Need | Why it doesn't fit | Alternative |
| --- | --- | --- |
| Real-time or streaming audiences | Builds are batch and take minutes, not seconds. | Use streaming or edge segmentation in Segment Builder. |
| Edit an existing audience's definition from chat | Coworker can't change an existing definition. | Recreate the audience under a new name. |
| Delete an audience from chat | Deleting audiences isn't available in Coworker. | Delete the audience in the **[!UICONTROL Audiences]** UI. |
| Add members incrementally | A refresh always replaces the full membership. | Define the full membership in the query. |
| Identity that remains nested in the `SELECT` output | The platform requires a root-level string column in the output. | Project the nested source field into a root-level string alias. Coworker casts numeric IDs to string automatically. |
| Refresh more often than once per hour | Sub-hourly refreshes aren't supported. | Choose a supported cadence, such as daily, weekly, or monthly. |
| Rule-based audiences on Profile attributes | These are created with a separate skill. | Use the rule-based audience creation skill, which works through Segment Builder. |

## Create an audience {#create-an-audience}

Define the membership criteria, review the estimated count, and confirm the build before you check its result.

### Step 1: Describe the audience

Enter a request in plain language, for example:

> Create an audience of customers who bought a product in the Dog Food category in the last 90 days but have not made any purchase in the last 30 days. Identity is email.

Coworker identifies which datasets hold the data. If the dataset name is ambiguous, Coworker confirms it with you. Coworker reads the columns that actually contain data, not only the columns declared in the schema.

If you already have SQL, paste it instead. Coworker validates it.

### Step 2: Review the membership filter and estimated count

Coworker writes the `SELECT` statement that defines membership. Coworker:

- Uses only columns it confirmed are present in the data.
- Returns exactly one row per identity, using `DISTINCT` or `GROUP BY` on the identity column. A customer with three qualifying orders is one member, not three.
- Projects the identity into a root-level string column in the `SELECT` output, using an alias for a nested source field and automatically casting numeric IDs to string.
- Validates the syntax with Query Service before it builds anything.
- Calculates an estimated count of distinct qualifying identities with `COUNT(DISTINCT identity)` and the final filter. This estimate does not consume Data Distiller compute hours.
- Warns you if a filter column is sparsely populated, with numbers. For example: "Only 34% of rows have a value for nextTreatmentDate, so this filter excludes the rest."

Review the membership filter and estimated count. If the filter does not match your request, ask Coworker to revise it before you continue.

### Step 3: Provide the audience details

Coworker asks for anything you haven't already given.

| Detail | Description |
| --- | --- |
| Audience name | Start with a letter or underscore. Use only letters, digits, and underscores after the first character. Audience names are unique and case-insensitive across the sandbox. |
| Primary identity column | The root-level string column in the `SELECT` output that identifies a person, such as email, CRM ID, ECID, phone, or customer ID. For a nested source field, use its output alias. |
| Identity namespace | Email, ECID, CRMID, Phone, or a custom namespace your organization defined. |
| Schema (optional) | The title of an existing XDM schema to attach the audience to. If you leave it blank, the platform generates an ad-hoc schema automatically. |

Coworker does not guess the identity namespace. Confirm the namespace that matches your identity column.

### Step 4: Confirm the build

Review the audience name, identity settings, membership filter, and estimated count before you confirm. The initial build consumes Data Distiller compute hours and starts only after your explicit approval. For example:

> Create `dog_food_lapsed_90d` with an estimated count of 12,480 distinct qualifying identities? This one-time build consumes Data Distiller compute hours and typically takes 5 to 15 minutes, sometimes up to about 30 minutes. Proceed?

If the SQL is narrower than your request, for example because Coworker substituted a column or approximated a bound, Coworker discloses the difference before you confirm. Approval of this build does not authorize recurring refreshes.

### Step 5: Wait for the build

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

After the initial build, you can optionally authorize recurring refreshes. Ask Coworker, for example, "Refresh this audience daily at 06:00 UTC." Coworker then:

1. Assembles a refresh statement that overwrites the audience membership with the current query result. Members who no longer qualify drop out, new qualifiers are added, and stale members don't accumulate.
2. Saves the statement as a Query Service template.
3. Confirms the cadence, such as daily, weekly, or monthly, and the run time. Schedule times are in UTC. For open-ended schedules, Coworker asks you to acknowledge that the schedule runs indefinitely.
4. Asks you to authorize the schedule separately from the initial build. Each scheduled run consumes Data Distiller compute hours and replaces the full audience membership. Coworker creates the schedule only after you confirm.

After you create the schedule, you can ask Coworker to:

- List your schedules.
- Pause a schedule.
- Change the cadence.
- Delete a schedule.
- Subscribe to failure alerts.

Deleting a schedule stops future scheduled refreshes; it does not delete the audience.

## Troubleshoot {#troubleshoot}

| Issue | Cause | What to do |
| --- | --- | --- |
| The estimated count is lower than you expect | A filter column is sparsely populated. | Review the warning from Coworker, then change the filter or use a different column. |
| The build fails with "column not found" | The query references a column that isn't in the dataset. | Update the request or SQL to use a column Coworker confirmed in the data. |
| The build fails with a duplicate audience name | Another audience in the sandbox already uses the name. Names are case-insensitive. | Use a different audience name. |
| The build fails because of the identity column | The identity column isn't a root-level string column in the `SELECT` output. | Project the identity into a root-level string alias in the output, even if the source field is nested. Coworker casts numeric IDs to string automatically. |
| You need to change an audience definition | Coworker can't edit an existing definition. | Recreate the audience under a new name. |
| You need to delete an audience | Coworker doesn't delete audiences. | Delete the audience in the **[!UICONTROL Audiences]** UI. |
| The build or refresh can't start | A Data Distiller entitlement is required. | Contact your Adobe administrator to verify your entitlement and review the reported error. |
| Create Audience is unavailable | Capability enablement is checked separately from Data Distiller entitlement. An unavailable skill alone does not establish that entitlement is missing. | Contact your Adobe administrator to check capability enablement separately from entitlement. |

## Related information {#related-information}

For related Coworker workflows, see the following guides:

- [SQL Data Preparation in Coworker](https://experienceleague.adobe.com/en/docs/cx-enterprise-ai/experience-cloud-ai/agents/sql-data-prep)
- [Execute Query in Coworker](../data-insights/sql-execution.md)

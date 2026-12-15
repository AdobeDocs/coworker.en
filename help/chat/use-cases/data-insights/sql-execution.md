---
title: Execute Query in Coworker
description: Learn how to run read-only SQL queries in Coworker, understand execution limits, and troubleshoot query results and failures.
keywords: Coworker, Execute Query, SQL, Query Service, read-only queries
solution: Experience Platform,Real-Time Customer Data Platform,CX Enterprise
---
# Execute Query in Coworker

>[!AVAILABILITY]
>
>Execute Query is available in limited capacity until February 1, 2027. If you need access before then, contact your account team.

To answer a question about your Adobe Experience Platform data, ask it in Adobe CX Enterprise Coworker. You can review the SQL and use Execute Query to get the answer in the same conversation. Execute Query runs read-only queries in Query Service.

For example, ask "How many records are in my `web_events` dataset?" Review the SQL that Coworker generates, then ask Coworker to run it. The query returns one row containing the total number of records in the dataset.

## Supported statements {#read-only}

Execute Query accepts a single `SELECT` or `WITH ... SELECT` statement per request. It rejects statements that write or change data and requests that contain more than one statement.

| Statement | Supported |
| --- | --- |
| `SELECT` | Yes |
| `WITH` (common table expression) followed by a `SELECT` | Yes |
| `INSERT` | No |
| `CREATE TABLE AS SELECT` (CTAS) | No |
| `DROP` | No |
| Other statements that write or change data | No |
| Multiple statements in one request | No |

Execute Query does not support writes or large exports. To save query results as an Experience Platform dataset, see [Generate output datasets from query results](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/create-datasets).

## Limits {#limits}

The following limits apply to Execute Query.

### Runtime {#runtime}

Coworker waits up to 10 minutes for a query result. If the query reaches that timeout, Coworker closes the connection without returning a result. The timeout alone does not confirm whether Query Service canceled the query.

To reduce runtime, add filters, narrow the date range, or select only the columns you need.

Execute Query runs on a warm interactive Query Service cluster at negligible cost. Creating an audience and running each scheduled audience refresh consume Data Distiller compute hours.

### Result size {#result-size}

While you refine a query, [SQL Data Preparation](https://experienceleague.adobe.com/en/docs/cx-enterprise-ai/experience-cloud-ai/agents/sql-data-prep) can preview up to five rows. When you run the query with Execute Query, the following limits apply to the result.

| Setting | Value |
| --- | --- |
| Default row limit | 1,000 rows |
| Maximum row limit | 10,000 rows |

If the query produces more result rows than the limit allows, Coworker returns only the rows up to that limit. A result with exactly as many rows as the limit can still be complete.

If you need the total number of matching records, ask Coworker to run a `COUNT(*)` query with the same filters. To see totals by category, aggregate the data with `GROUP BY`. To inspect individual records, narrow the query with a filter. To save query results as a dataset, see [Generate output datasets from query results](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/create-datasets).

### Concurrency {#concurrency}

Execute Query and the Query Service UI share the interactive session pool for the sandbox. Queries from either interface can use all available sessions.

If the pool is full, Coworker waits and retries once automatically.

## Data access and permissions {#data-access}

You can query only the data you already have permission to access in Adobe Experience Platform.

## Troubleshoot SQL execution {#troubleshoot}

Use this table if your query fails or returns fewer rows than expected.

| Issue | Cause | What to do |
| --- | --- | --- |
| Coworker rejects the SQL statement | The request contains multiple statements or an unsupported statement. | Rewrite the query as a single `SELECT` or `WITH ... SELECT` statement. See [Supported statements](#read-only). |
| Coworker times out after 10 minutes without returning a result | Coworker reached its wait limit and closed the connection. | Add filters, narrow the date range, or select fewer columns before running the revised query. |
| You receive fewer rows than expected | The query may have produced more rows than the [result limit](#result-size) allows. | For a total, ask Coworker to count the matching records with `COUNT(*)` and the same filters. To inspect individual records, narrow the query. |
| The query fails because the session pool is full | All interactive sessions are in use. | Run the query again later. |

## Related information {#related-information}

For related Coworker workflows, see the following guides:

- [SQL Data Preparation in Coworker](https://experienceleague.adobe.com/en/docs/cx-enterprise-ai/experience-cloud-ai/agents/sql-data-prep)
- [Create an audience with SQL in Coworker](../audiences/create-audience.md)

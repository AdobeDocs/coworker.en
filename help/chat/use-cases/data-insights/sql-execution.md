---
title: Execute Queries in Coworker
description: Learn how to run read-only SQL queries in Coworker, understand execution limits, and troubleshoot query results and failures.
keywords: Coworker, Execute Query, SQL, Query Service, read-only queries
solution: Experience Platform,Real-Time Customer Data Platform,CX Enterprise
---
# Execute queries in Coworker

>[!AVAILABILITY]
>
>Execute Query is available in limited capacity until February 1, 2027. If you need access before then, contact your account team.

To answer questions about your Adobe Experience Platform data, use Execute Query in Adobe CX Enterprise Coworker. Execute Query returns read-only results from Query Service and does not modify your data. The following sections describe supported SQL, execution limits, data access, and troubleshooting.

For example, you can ask Coworker, "How many records are in my `web_events` dataset?". Review the SQL that Coworker generates, then ask it to run the query. Coworker returns the record count in the conversation.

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

Execute Query runs on a warm interactive Query Service cluster at negligible cost. Creating an audience and running each scheduled audience refresh consume Data Distiller compute hours.

Coworker waits up to 10 minutes for a query result. If the query reaches that timeout, Coworker closes the connection without returning a result. The timeout alone does not confirm whether Query Service canceled the query.

To reduce runtime, add filters, narrow the date range, or select only the columns you need.

### Result size {#result-size}

[SQL Data Preparation](https://experienceleague.adobe.com/en/docs/cx-enterprise-ai/experience-cloud-ai/agents/sql-data-prep) shows a five-row preview while you refine a query. When you run the query with Execute Query, the following limits apply to the rows Coworker returns.

| Setting | Value |
| --- | --- |
| Default row limit | 1,000 rows |
| Maximum row limit | 10,000 rows |

If more rows match than the selected limit allows, Coworker returns rows up to that limit and flags the result as truncated. A truncated result contains only some of the matching rows. A result with exactly as many rows as the limit can still be complete.

If you need the total number of matching records, ask Coworker to run a `COUNT(*)` query with the same filters. To see totals by category, aggregate the data with `GROUP BY`. To inspect individual records, narrow the query with a filter. To save query results as a dataset, see [Generate output datasets from query results](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/create-datasets).

### Concurrency {#concurrency}

Execute Query shares the sandbox's interactive Query Service session pool with the Query Service UI. Activity in either interface can exhaust the available sessions.

If the pool is full, Coworker automatically backs off and retries once.

## Data access and permissions {#data-access}

Coworker runs queries with the access tied to your Adobe identity. You can query only the data that you're already entitled to in Experience Platform.

## Troubleshoot SQL execution {#troubleshoot}

| Issue | Cause | What to do |
| --- | --- | --- |
| Query is rejected | The input isn't a single `SELECT` or `WITH ... SELECT` statement, or it contains a write operation such as `INSERT`, CTAS, or `DROP`. | Rewrite the request as a single read-only `SELECT` or `WITH ... SELECT` statement. For dataset creation outside Execute Query, see [Generate output datasets from query results](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/create-datasets). |
| Query stops after 10 minutes | The query reached the 10-minute timeout and the connection was closed. | Add filters, reduce the date range, or select fewer columns, then run the query again. |
| Results are flagged as truncated | The query returned more rows than the selected limit. | Aggregate or filter the data so it returns fewer rows. The maximum limit is 10,000 rows. To save results as a dataset, see [Generate output datasets from query results](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/create-datasets). |
| Query fails because the session pool is full | Other users or queries are using the shared Query Service session pool. | Coworker backs off and retries once automatically. If the retry fails, run the query again later. |

## Related information {#related-information}

For related Coworker workflows, see the following guides:

- [SQL Data Preparation in Coworker](https://experienceleague.adobe.com/en/docs/cx-enterprise-ai/experience-cloud-ai/agents/sql-data-prep)
- [Create an audience with SQL in Coworker](../audiences/create-audience.md)

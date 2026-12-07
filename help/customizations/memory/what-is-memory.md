---
title: Coworker Memory
description: Learn about supported preferences in Coworker Memory and their use across conversations. Explore working defaults, response styles, and memory scope boundaries.
role: User, Developer
level: Beginner, Intermediate
doc-type: Feature Video
duration: 201
last-substantial-update: 2026-09-22
jira: KT-22451
---

# Memory in Coworker

Use Memory in Adobe CX Enterprise Coworker to save supported professional preferences and working defaults across conversations. Explicitly ask Coworker to remember a preference so you do not need to repeat it.

Coworker applies saved preferences automatically when relevant to a later conversation. It does not automatically create memories from inferred habits or ordinary conversation.

<!-- Publication review: Target release is December 16, 2026, for all Coworker customers. Coordinate publication with the release. Capacity limits remain unconfirmed. -->

<!-- Video review: Check business terminology at 00:27, reporting details at 01:43 through 02:24, and editing at 02:45. Reporting preferences and time zone defaults are supported. Align terminology claims with scope exclusions and editing instructions with updates through chat. -->

>[!VIDEO](https://video.tv.adobe.com/v/3503657/?quality=12&learn=on)

For written guidance, see [Save a preference](#storing-preferences-in-memory).

## Supported preferences {#understanding-memory}

Save preferences in these four groups. Each example explicitly requests a preference for future use.

| Preference group | Supported content | Example request |
| --- | --- | --- |
| Role and Identity | Professional role, job title, team, or preferred name. | Remember that I am a marketing strategist. |
| Working Context / Defaults | Default workspace, sandbox, dataset, data view, report suite, environment, or time zone, plus reporting preferences. | Remember that my default time zone is America/Denver. |
| Response / Interaction Style | Tone, brevity, explanation detail, or response structure. | Always give me a short overview before the detailed explanation. |
| Output and Artifact Formatting | Preferred delivery format, such as a table, chart, or file. | Remember that I prefer results in a table. |

Role and Identity covers professional context, not unrestricted personal information.

## Save a preference {#storing-preferences-in-memory}

State the preference you want Coworker to retain, rather than assuming it will learn from a passing comment.

1. Ask Coworker to remember a supported preference, such as your default sandbox or preferred output format.
1. Review the confirmation card or notification in chat when Coworker saves, updates, or removes a memory.

Memory requests do not support partial acceptance. Keep each request focused on a supported preference.

Coworker evaluates whether a requested preference is valid before saving it.

## Unsupported memory content {#unsupported-memory-content}

An explicit request does not expand what Memory supports. The following content falls outside this release's memory scope:

| Content | Example |
| --- | --- |
| Business rules or logic | A business definition of churn as 90 days of inactivity. |
| Glossary or terminology mappings | A mapping from online orders to a particular analytics metric. |
| Reusable workflows or procedures | A standing procedure for preparing and publishing a campaign report. |

Keep working defaults separate from business meaning. A default data view identifies where you usually work. It does not define a metric, calculation, or terminology mapping.

## Saved preferences in conversations {#saved-preferences-in-conversations}

Coworker applies saved preferences when they are relevant. Not every preference affects every response.

For example, save your default data view and your preference for tables. In a later analytics conversation, Coworker can use those preferences when selecting the working context and presenting results.

This example covers the data view default and presentation format, not a saved business calculation or metric definition.

You can also request reporting preferences for datasets, report suites, dimensions, and filters. Coworker evaluates whether each requested preference is valid. These preferences do not expand Memory's scope to business rules or terminology mappings.

## Manage your memories {#managing-memory}

Manage memories at the user level. You can view saved memories, delete them, or disable Memory.

To edit a saved preference, ask Coworker to update it in chat. For example, ask it to remember that you now prefer tables instead of charts.

Review the confirmation card or notification in chat when Coworker updates or removes a memory.

<!-- Draft review: Verify exact UI labels and navigation before adding management procedures. Source conversation inspection, category filters, and saved history controls remain unconfirmed. -->

## Memory and conversation history {#memory-vs-conversation-history}

Use conversation history to return to a previous chat and review what happened. Use Memory to carry selected preferences into later conversations.

Memory is not a record of every conversation. Saving a preference does not preserve an entire report, analysis, or campaign workflow for later execution.

## Memory and Business Context {#memory-vs-business-context}

Use Memory for your supported preferences and working defaults. Business Context concerns shared organizational meaning rather than individual response preferences.

Memory does not replace organizational data sources, permissions, or governance controls. Do not use it as an organizational knowledge base.

## Memory boundaries {#important-considerations}

Treat Memory as personalization, not as a system of record. Do not rely on it as the authoritative source for customer data, campaign performance, legal requirements, or security decisions.

Saved memories do not expire by default.

A saved default does not grant access to Adobe products or data, provide additional permissions, or override governance controls. Follow your organization's policies and administrator guidance.

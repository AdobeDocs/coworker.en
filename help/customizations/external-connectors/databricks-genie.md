---
title: Databricks Genie One External Connector
description: Learn how to configure the Databricks Genie One external connector in CX Enterprise Coworker with per-person OAuth sign-in and the required scopes for data access.
role: Admin, User
level: Beginner
badgeBeta: label="Beta" type="Informative" tooltip="This connector is in beta."
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: CX Enterprise Coworker
hide: true
---

# Databricks Genie One external connector {#databricks-genie}

Use the [!DNL Databricks Genie One] external connector to ask questions about your [!DNL Databricks] data in plain language in Adobe CX Enterprise Coworker. [!DNL Genie One] writes the SQL and returns the answers in chat. The connector links Coworker to the [!DNL Genie One] Model Context Protocol (MCP) server in your [!DNL Databricks] workspace.

>[!AVAILABILITY]
>
>The [!DNL Databricks Genie One] external connector is in beta. The documentation and the functionality are subject to change.

## Connector configuration {#connector-configuration}

The connector configuration process has two separate parts:

* **Organization setup:** An administrator connects Coworker to a [!DNL Databricks] workspace, configures the OAuth app connection, and selects the tools that members can use.
* **Member access:** Each member signs in with their own [!DNL Databricks] identity. Access follows the permissions of that person.

**[!UICONTROL Each person signs in]** is the only supported sign-in option. The connector uses OAuth user-to-machine (U2M) authorization. Organization service principal sign-in is not supported.

Coworker does not grant additional [!DNL Databricks] permissions. [!DNL Databricks] enforces [!DNL Unity Catalog] permissions on every request using the identity of the signed-in person.

## Prerequisites {#prerequisites}

This connector works with [!DNL Databricks Genie One]. It does not support legacy [!DNL Genie] space MCP URLs. To connect another [!DNL Databricks] MCP server, such as a [!DNL Databricks SQL] server, add it separately as an integration.

Before you begin, make sure that you have the following:

* **For organization setup:** An account with permission to manage organization connectors in Coworker.
* **For the [!DNL Databricks] workspace:** The HTTPS URL of a workspace where [!DNL Genie One] is available.
* **For per-person sign-in:** A [!DNL Databricks] OAuth app connection and its client ID. You also need a [!DNL Databricks] administrator who can register the Coworker redirect URL.
* **For OAuth scopes:** The `ai-gateway` scope for [!DNL Genie One] access and `offline_access` for refresh tokens.
* **For [!DNL Databricks] access:** Workspace, [!DNL Genie], and data permissions for each member. Coworker does not grant these permissions.

>[!IMPORTANT]
>
>Never share client secrets, access tokens, or other credentials in screenshots, chats, or support tickets.

For instructions, see the following [!DNL Databricks] documentation:

* [Genie One MCP](https://docs.databricks.com/aws/en/agents/mcp-tools/genie-mcp){target="_blank"}
* [Enable or disable partner OAuth applications](https://docs.databricks.com/aws/en/integrations/enable-disable-oauth){target="_blank"}
* [Authorize user access to Databricks with OAuth](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-u2m){target="_blank"}

## Configure the connector for your organization {#configure-organization}

Administrators make the [!DNL Databricks Genie One] connector available to everyone in the organization. Changes on the organization page apply to all users in your organization. Only an organization administrator can add this connection. Members cannot configure it from the **[!UICONTROL User]** view.

1. Open **[!UICONTROL Customizations]**, select **[!UICONTROL Org]**, and then select **[!UICONTROL External Connectors]**. On the **[!UICONTROL Databricks Genie One]** card, select **[!UICONTROL Configure]**.

1. In the connector setup dialog, enter your workspace URL or the [!DNL Genie One] MCP URL in **[!UICONTROL Server URL]**. Coworker saves the source in this format:

   ```text
   https://<workspace-host>/ai-gateway/mcp-services/system.ai.genie_one_mcp
   ```

   Use the URL for your own workspace. Coworker rejects URLs that do not use HTTPS or that use unsupported paths. Legacy [!DNL Genie] space URLs, such as `/api/2.0/mcp/genie/<space-id>`, are not supported.

1. Complete the OAuth app settings for **[!UICONTROL Each person signs in]**. Each member authorizes the app with their own [!DNL Databricks] identity.

   | Setting | Description |
   | --- | --- |
   | **[!UICONTROL Redirect URL]** | Read-only. Copy this URL, and add it when you register Coworker as an OAuth app connection in your [!DNL Databricks] account console. For instructions, select **[!UICONTROL How to add an OAuth app connection]** in the dialog. The redirect URL differs between environments, so always copy it from the dialog. |
   | **[!UICONTROL OAuth app client ID]** | Required. The client ID that [!DNL Databricks] shows after you create the app connection. Coworker uses it to send each person to the [!DNL Databricks] sign-in page. |
   | **[!UICONTROL OAuth app client secret]** | Optional. Enter the secret only if you created the app connection as a confidential client. Without a client secret, the app uses a public client configuration. |

   The connector requests the `ai-gateway` scope for [!DNL Genie One] access and `offline_access` for refresh tokens. A token with the `genie` scope returns HTTP 403 from [!DNL Genie One]. Do not use `genie` in place of `ai-gateway`.

   Coworker derives the OAuth URLs from the workspace. The authentication type and connection protocol are fixed and read-only. Follow the approval process of your organization for the OAuth app and the access it requests.

1. Under **[!UICONTROL Tools available to users]**, choose the tools that members can use. The connector provides the following tools, all available by default:

   | Tool | Description |
   | --- | --- |
   | `genie_ask` | Ask [!DNL Genie] a question. |
   | `genie_poll_response` | Check the status of a response that is still in progress. |
   | `genie_get_query_result` | Retrieve query results. |
   | `genie_cancel_response` | Cancel a response. |

   To block a tool for everyone in your organization, remove its tag. Coworker saves removed tools as exclusions for your organization. At least one tool must stay enabled. After you remove a tool, the **[!UICONTROL Restore all tools]** option appears. Select it to clear the exclusions and make all tools available again.

   Members can see and use only the tools that you leave enabled, and they cannot change the tool selection. Enabling a tool does not give members additional [!DNL Databricks] permissions. The tool timeout is fixed at 300 seconds.

1. Review **[!UICONTROL Access and permissions]**, and then select **[!UICONTROL Save connection]**. The **[!UICONTROL Databricks Genie One]** card shows **[!UICONTROL Configuration saved]**.

   Select **[!UICONTROL View configuration]** to review the workspace, authentication, enabled tools, and tool timeout. Then select **[!UICONTROL Test]** to check the connection.

A successful test does not confirm that each member has the required [!DNL Databricks] permissions.

## Use the connector as a member {#use-as-member}

After an administrator configures the connector, open it from your own **[!UICONTROL Customizations]** view. Members can view and test the connection, but cannot change or remove it.

1. Open **[!UICONTROL Customizations]**, select **[!UICONTROL User]**, and then select **[!UICONTROL External Connectors]**.

1. Find the **[!UICONTROL Databricks Genie One]** card. If your organization has not configured the connector, the card shows **[!UICONTROL Not configured]** and **[!UICONTROL Not available yet. Your admin needs to set this up.]** There is no **[!UICONTROL Configure]** button for members, so ask your administrator to [configure the connector](#configure-organization).

1. When the card shows **[!UICONTROL Sign-in required]**, open the connector, start the sign-in, and sign in to [!DNL Databricks] with the intended account. Complete any required single sign-on (SSO) or multi-factor authentication (MFA) steps.

1. After you return to Coworker, confirm that the connector shows **[!UICONTROL Connected]**. Review the tools that your administrator enabled, and select **[!UICONTROL Test connection]** if needed.

   A successful test shows **[!UICONTROL Connection successful]** and the number of available tools.

The member view is read-only. It shows the connection status and the tools your administrator enabled. You do not enter the OAuth client secret of the organization or change the tool selection. If the connection fails, the connector details show an error and technical details. Copy the technical details and share them with your administrator.

A connected status does not guarantee access to specific data. [!DNL Databricks] workspace, [!DNL Genie], and data permissions still apply.

## Troubleshoot access {#troubleshoot-access}

If setup, sign-in, or access fails, check the following with your administrator:

| Issue | What to check |
| --- | --- |
| The server URL is rejected | The URL uses HTTPS and is either the workspace origin or the exact [!DNL Genie One] MCP URL. Remove legacy [!DNL Genie] space paths and other unsupported paths. |
| OAuth sign-in fails or the redirect URL does not match | The [!DNL Databricks] OAuth app connection has the exact redirect URL from the same Coworker environment. The client ID and, if used, the client secret are correct. |
| [!DNL Genie One] returns HTTP 403 | The OAuth token has the `ai-gateway` scope, not the `genie` scope. The connector also requests `offline_access` for refresh tokens. |
| Sign-in succeeds, but [!DNL Genie] requests fail | The signed-in member has the required workspace, [!DNL Genie], and data permissions. Your administrator can review the technical details and the enabled tools. |
| A member cannot see or configure the connector | An administrator must configure [!DNL Databricks Genie One] in the **[!UICONTROL Org]** view first. Members cannot create this connection. |

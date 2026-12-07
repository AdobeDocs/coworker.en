---
description: Learn how to open Coworker Chat, set your organization and sandbox, send your first message, and customize skills, integration servers, and memory.
title: Get Started with Coworker Chat
jira: KT-22106
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
---
# Get started with Coworker Chat {#ui-guide}

Coworker Chat lets you work with your Adobe CX Enterprise data and tools by asking for what you need in plain language. Use this page to open Coworker Chat, send your first message, and set it up the way you work. 

## Availability

[!DNL Coworker] [!UICONTROL Chat] is available as an immersive experience, a full-page workspace, and as an in-product experience in some [!DNL CX Enterprise] applications. 

The following table shows where each experience is available.

| CX Enterprise application | Immersive experience | In-product experience |
|---|---|---|
| Real-Time CDP | Available now | Coming soon |
| Adobe Journey Optimizer | Available now | Coming soon |
| Adobe Journey Optimizer B2B Edition | Available now | Coming soon |
| Adobe Campaign v8 | Available now | Available now |
| Customer Journey Analytics | Available now | Available now |
| Customer Journey Analytics B2B edition | Available now | Available now |
| Content Analytics | Available now | Available now |
| Marketing Campaign Analytics | Available now | Coming soon |
| Adobe Analytics | Available now | Coming soon |
| Workfront | Available now | Available now |
| Target | Available now | Available now |
| AEM | Available now | Available now |
| Marketo Engage | Available now | Coming soon |
| Marketo Optimizer | Available now | Available now |

## Sign in to [!DNL Coworker] {#sign-in}

Sign in to [!DNL Coworker] using your Adobe credentials.

1. [Sign in](https://experienceleague.adobe.com/en/docs/core-services/interface/experience-cloud#sign-in-to-cx-enterprise) to CX Enterprise using your Adobe ID.

   After signing in, you can open [!DNL Coworker] from the [!DNL CX Enterprise] application menu or by using a direct link:

   * From within [!DNL CX Enterprise], click the application selector menu ![Product menu icon](./assets/apps-icon.png), then click **[!DNL Coworker]**.

   * To use a direct link, go to [https://experience.adobe.com/#/coworker](https://experience.adobe.com/#/coworker).

1. To start a chat, click **[!UICONTROL New chat]** in the navigation rail.

## Learn the basics of Coworker Chat

>[!VIDEO](https://video.tv.adobe.com/v/3498558?learn=on)

## Specify your Coworker preferences {#preferences}

At the bottom left of the interface, you can specify options and preferences that determine which data, skills, and connected tools a chat conversation can reach.

![Organization](./assets/get-started-organizations.png)

| Setting / option | Use it to |
| --- | --- |
| Account name and email | Confirm the Adobe account you are signed in with. |
| **[!UICONTROL Notifications]** (bell icon) | View your [notifications](https://experienceleague.adobe.com/en/docs/core-services/interface/features/account-preferences#subscribe-to-notifications-in-experience-cloud). |
| **[!UICONTROL Theme]** | Switch between the Light and Dark themes. |
| **[!UICONTROL App settings]** | View account details and workspace settings. |
| **[!UICONTROL Preferences]** | Open your account [preferences](https://experienceleague.adobe.com/en/docs/core-services/interface/features/account-preferences). The arrow indicates that the page opens outside Coworker. |
| **[!UICONTROL Organization]** | Choose the IMS [organization](https://experienceleague.adobe.com/en/docs/core-services/interface/administration/organizations) you want to work in. The menu shows the current organization, and a check mark identifies the selected one in the list. |
| **[!UICONTROL Sandbox]** | Choose the Experience Platform [sandbox](https://experienceleague.adobe.com/en/docs/experience-platform/sandbox/home) you want to work in. The menu shows the current sandbox and its type, for example **Prod**. |
| **[!UICONTROL CX Applications]** | Go to another CX Enterprise application connected to your account. |
| **[!UICONTROL Sign Out]** | Sign out of your Adobe account. |

## Get familiar with Coworker features {#interface-features}

Coworker has two main areas: the navigation rail on the left and the chat window that fills the rest of the screen. To collapse the navigation rail so that it shows only icons, click the collapse icon next to the product name. 

* Navigation rail:

   ![Coworker left-navigation](./assets/get-started-left-navigation.png)

* Chat window (shown here with the **[!UICONTROL Chats]** page open):

   ![Coworker chat](./assets/get-started-canvas.png)

From the navigation rail, the following features let you chat with Coworker and return to recent work:

| Option | Use it to |
| --- | --- |
| **[!UICONTROL New chat]** | Start a conversation. [!UICONTROL Coworker Chat] saves your current chat to your history. |
| **[!UICONTROL Home]** | Return to the greeting, the input box, and suggested prompts. |
| **[!UICONTROL Chats]** | Search, pin, archive, or delete past conversations. |
| **[!UICONTROL Artifacts]** | Open the artifacts that Coworker Chat created in your conversations. |
| **[!UICONTROL Experience Context]** | Connect Coworker to your existing Adobe applications (like Marketo Engage) and other enterprise systems, so it can access and reason over all relevant customer and account data.  |
| **[!UICONTROL Customizations]** | Manage skills, integrations, marketplaces, plugins, and memory. |
| **[!UICONTROL Recents]** | Open your latest conversations. Click **[!UICONTROL View all]** to open the Chats page. |
| **[!UICONTROL Pinned]** | Open conversations you starred. Click **[!UICONTROL View all]** to see them on the Chats page. |

## Ask Coworker anything {#message}

On the Coworker home page, you can type your question or select a suggested prompt, based on what Coworker Chat can do in your sandbox. 

To ask Coworker a question:

1. [Open Coworker](#sign-in).
1. Do one of the following:

   * Select a prompt under **[!UICONTROL Suggested for you]**. Coworker Chat adds it to the input box, where you can edit it.
   * Enter your own request in the **[!UICONTROL Ask Coworker anything]** box.

1. (Optional) Add context, choose how Coworker Chat responds, or dictate your message. See [Add context and choose a response style](#input-options).
1. Click **[!UICONTROL Send]**.

>[!TIP]
>
>Suggested prompts show the kinds of tasks Coworker Chat supports, such as moving schemas between sandboxes, finding anomalies in a journey, and validating a dataset.

To point Coworker Chat at a specific object in your sandbox, type **+** in the input box and Click a schema, journey, dataset, or other object. This is called an entity mention. It tells Coworker Chat exactly which object you mean.

## Add context and choose a response style {#input-options}

The toolbar below the input box controls what you attach, how Coworker Chat approaches the task, and how much of its work you see.

| Control | Use it to |
| --- | --- |
| **[!UICONTROL +]** (Attach) | Add a file or a sandbox object to your message. |
| **[!UICONTROL Plan mode]** | Review a step-by-step plan before Coworker Chat acts. |
| **[!UICONTROL Transcript view]** (labeled with the current view, such as **[!UICONTROL Normal]**) | Choose how much of Coworker Chat's activity you see. |
| **[!UICONTROL Microphone]** | Dictate your message. Click it again to stop recording. |
| **[!UICONTROL Send]** (arrow icon) | Send your message. The control is unavailable until you enter a message. While Coworker Chat responds, this control becomes **[!UICONTROL Stop]**, which interrupts the response. |

### Attach a file or object

Attach a file or object when Coworker Chat needs more information to do the work. 

1. Click **[!UICONTROL +]** in the input box.
1. Click one of the following:

   * **[!UICONTROL Attach file]**: Upload a file for Coworker Chat to read and reference.
   * **[!UICONTROL Add data or object]**: Reference an object in your sandbox, such as a dataset or schema, so Coworker Chat works against your live data.

### Review a plan before Coworker Chat acts {#plan-mode}

Use Plan mode for complex tasks or tasks that change data. When Plan mode is on, Coworker Chat proposes a plan and waits for your approval before it carries it out. When Plan mode is off, Coworker Chat starts the work right away.

1. Click **[!UICONTROL Plan mode]** in the input toolbar to turn it on.
1. Send your message.
1. Review the plan and approve it to continue.

### Choose a transcript view

The transcript view controls how much of Coworker Chat's reasoning and tool activity appears in the conversation.

1. In the input toolbar, click the transcript view control. It shows the current view, such as **[!UICONTROL Normal]**.
1. Click a view:

   | View | What you see |
   | --- | --- |
   | **[!UICONTROL Normal]** | A summary of key thinking steps and tool activity. |
   | **[!UICONTROL Focus]** | Mostly the answer. Coworker Chat hides most intermediate steps. |
   | **[!UICONTROL Verbose]** | Every thinking step, skill load, file read, and query. |

## Review a response

Coworker Chat shows its work as it goes, then returns an answer. A response can include its reasoning, a record of the tools it used, artifacts, and a summary. 

![A conversation with a response and the input box](./assets/get-started-message.png)

When a response is long, click the arrow that appears over the response to jump to the end. Coworker Chat displays the following notice below the input box: "Responses are generated using AI, and may be inaccurate. Check before using." Review responses before you act on them.

### Follow the activity

While Coworker Chat works, you can follow and verify what it does. In the **[!UICONTROL Normal]** view, a one-line summary of its activity appears above the answer, for example "Loaded 3 skills, read 1 file, and 2 more steps". Click the summary to expand it, and expand any entry to see more detail. The entries include:

* **Thought for**: A collapsible block with Coworker Chat's reasoning and how long it took.
* **Loaded skill**: The specialized capability Coworker Chat used for the task.
* **Read file** and **Ran 1 query**: The files Coworker Chat read and the queries it ran, with the time each took.

>[!TIP]
>
>Set **[!UICONTROL Transcript view]** to **[!UICONTROL Verbose]** to see every step, or to **[!UICONTROL Focus]** to hide them.

### Work with artifacts

Coworker Chat shows results, such as a table of audiences, as artifact cards in the response. You can download a table artifact as a CSV file from its card. When a response includes more than one artifact, use **[!UICONTROL Previous]** and **[!UICONTROL Next]** to move between them.

### Use the summary

Below the artifacts, Coworker Chat explains what the results mean, highlights notable findings, and suggests follow-up actions. Use these suggestions to continue the conversation.

### Rate and copy a response

Each response includes controls that you can use to give feedback or reuse the content.

* Click **[!UICONTROL Thumbs up]** or **[!UICONTROL Thumbs down]** to rate the response. Your rating helps improve future answers.
* Click **[!UICONTROL Copy]**, then choose **[!UICONTROL Copy as Markdown]** to keep formatting or **[!UICONTROL Copy as Plain Text]** to remove it.

## Manage your chats

Your chat history keeps past conversations so you can return to them. Click **[!UICONTROL Chats]** in the navigation rail to open it. Conversations are grouped by date, and each row shows the title and the number of turns.

On the Chats page, you can:

* Enter a name in **[!UICONTROL Search by title]** to find a conversation.
* Click **[!UICONTROL Show pinned]** to see only the conversations you starred.
* Click **[!UICONTROL Show archived]** to see archived conversations.
* Click **[!UICONTROL New chat]** to start a conversation.

To pin, rename, archive, or delete a conversation, click the row menu (**[!UICONTROL …]**) on its row and choose an option.

## Customize Coworker Chat

[!UICONTROL Customizations] is where you control what [!UICONTROL Coworker Chat] can do. Click **[!UICONTROL Customizations]** in the navigation rail, then choose a tab: **[!UICONTROL Skills]**, **[!UICONTROL Integrations]**, **[!UICONTROL Marketplaces]**, **[!UICONTROL Plugins]**, or **[!UICONTROL Memory]**.

### Add and view skills

Skills are specialized capabilities that Coworker Chat uses automatically when they apply. You can also start a skill yourself by typing **/** in the chat. The **[!UICONTROL Skills]** tab lists every installed skill.

1. On the **[!UICONTROL Skills]** tab, click **[!UICONTROL Add Skills]** to install skills from a new source.
1. Enter a name in **[!UICONTROL Search]** to find a skill. 
   Use the view toggle to switch between grid and list layouts.
1. Select a skill to see the plugin it belongs to, when Coworker Chat uses it, and the files it includes.

1. (Optional) Click **[!UICONTROL View SKILL.md]** to read the full skill definition, or click **[!UICONTROL Remove Source]** to uninstall the skill.

### Connect a server {#server}

Server a integration connects Coworker Chat to external tools and services, such as Adobe Journey Optimizer, Adobe Campaign v8, Real-Time CDP, Target, and Workfront. 

1. Navigate to **[!UICONTROL Customizations]** > **[!UICONTROL User]** > **[!UICONTROL Integrations]**

   ![The Servers tab](./assets/get-started-customizations.png)

   The **[!UICONTROL Integrations]** tab lists your connected servers and the number of active connections. Each card shows the server name, its endpoint, and tags that describe what it provides.

1. On Customizations, click **[!UICONTROL Add server]**.

   ![The Add integrations](./assets/get-started-add-integrations.png)

1. Complete the following fields and options:

   * **[!UICONTROL Server name]** (required): Enter a name that identifies the server in your list of integrations, for example `github` or `slack`.
   * **[!UICONTROL Source URL or command]** (required): Enter the address that Coworker Chat connects to, for example `https://mcp.example.com/sse`.
   * **[!UICONTROL Connection type]**: Select the protocol that the server uses to communicate with Coworker Chat, either **[!UICONTROL SSE]** (server-sent events) or **[!UICONTROL HTTP]**. The default is **[!UICONTROL SSE]**.
   * **[!UICONTROL Tool timeout (seconds)]**: Set how long Coworker Chat waits for a tool on this server to respond before it stops the request. The default is 60 seconds.
   * **[!UICONTROL Authentication]**: Select how Coworker Chat proves its identity to the server. The default is **[!UICONTROL None]**, which sends no credentials. Select another method if the server requires credentials.
   * **[!UICONTROL Headers]**: Click **[!UICONTROL Add header]** to send extra HTTP headers, such as an API key, with every request to the server. This option is optional.

1. Click **[!UICONTROL Add]**.

### Add a marketplace

A marketplace is a registry of plugins that you can browse and install from. On the **[!UICONTROL Marketplaces]** tab, click **[!UICONTROL Add Marketplace]** to register a new one. Use **[!UICONTROL Search]** or filter by group to narrow the list. A marketplace with a **Ready** status is available to install from.

### Manage plugins

A plugin bundles skills and servers so that you can install and manage them together. The **[!UICONTROL Plugins]** tab shows your installed plugins.

* Click **[!UICONTROL Browse Marketplaces]** to find new plugins.
* Filter by marketplace to see where each plugin came from.
* Click **[!UICONTROL Uninstall]** to remove a plugin and everything it bundles.

### Manage memory

Explicitly ask Coworker Chat to remember supported professional preferences and working defaults. Coworker applies saved preferences automatically when relevant in later conversations.

You can view saved memories, delete them, or disable Memory at the user level. To edit a preference, ask Coworker Chat to update it in chat.

For supported examples and scope boundaries, see [Memory in Coworker](/help/customizations/memory/what-is-memory.md).

<!-- Draft review: Verify exact UI labels and navigation before adding management procedures. Source conversation inspection, category filters, and saved history controls remain unconfirmed. -->

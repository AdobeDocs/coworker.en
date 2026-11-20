---
title: Global Readiness in CX Enterprise Coworker
description: Learn about language support and global readiness in Adobe CX Enterprise Coworker. Explore supported languages, conversation behavior, and content localization.
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
hide: true
---

# Global readiness {#global-readiness}

Use Adobe CX Enterprise Coworker in your supported language to interact with Coworker Chat and localize content for target markets. Global readiness covers the product interface, multilingual conversations, and content localization.

>[!AVAILABILITY]
>
>This draft describes global readiness capabilities planned for November 30, 2026. Details remain subject to release confirmation.

<!-- Draft: Keep hidden from navigation and search until technical approval and the publication date are confirmed. -->

## Global readiness capabilities {#global-readiness-capabilities}

Use the following capabilities to work across languages and adapt content for your audience.

| Capability | What you can do |
| --- | --- |
| Localized product experience | Use the Coworker interface in a supported language. |
| Multilingual conversations | Interact with Coworker Chat in a supported language and switch languages during a conversation. |
| Content localization | Adapt content for the language and culture of your target market. |

<!-- Confirm final localized interface coverage, Project templates, and supported content formats. The examples show observed behavior, not complete localization. -->

### Localized interface examples {#localized-interface-examples}

Use the following French examples to distinguish interface labels from prompts and project content.

The home page includes a French greeting and interface labels. Some suggested prompts remain in English in this example.

![The home page displays a French greeting and interface labels alongside English suggested prompts.](./assets/global-readiness/welcome-home-page.png){zoomable="yes"}

The [!UICONTROL Projects] page displays French navigation, controls, and status labels. Project and template names remain in English in this example.

![The Projects page displays French controls and status labels alongside English project and template names.](./assets/global-readiness/projects-in-french.png){zoomable="yes"}

Within a project, some interface labels appear in French, while workflow step names remain in English.

![A project workflow displays French status labels and English workflow step names.](./assets/global-readiness/projects-workflow-in-french.png){zoomable="yes"}

### Use a localized prompt {#use-localized-prompt}

Use a prompt in your supported language to start a conversation.

1. Find a prompt in your language.

   This French example includes a prompt to create an audience of high value loyalty members in California.

   ![The prompt list includes a French audience creation prompt alongside prompts in English.](./assets/global-readiness/prompt-in-french.png){zoomable="yes"}

1. Select the prompt and review the response.

   In this example, Coworker Chat responds in French and identifies reusable audiences.

   ![Coworker Chat responds in French to the selected audience creation prompt and reports seven matching audiences.](./assets/global-readiness/prompt-response-in-french.png){zoomable="yes"}

## Supported languages {#supported-languages}

Global readiness supports 10 languages.

- English
- Spanish
- French
- German
- Italian
- Brazilian Portuguese
- Simplified Chinese
- Traditional Chinese
- Japanese
- Korean

<!-- Confirm exact locale variants and any differences in language coverage across capabilities and certified skills. Do not infer locale codes. -->

## Conversation language behavior {#conversation-language-behavior}

Coworker Chat uses your Adobe account language preference as the initial default before you start a conversation. As you interact, Coworker Chat adapts to the supported language you write in. Your conversation language takes precedence over the initial account preference.

To switch languages during a conversation, write your next message in another supported language.

### Start a French conversation {#start-french-conversation}

Write in French to interact with Coworker Chat in French.

- Send `Bonjour!` to start the conversation.

  ![Coworker Chat responds in French to the greeting Bonjour.](./assets/global-readiness/french-conversation.png){zoomable="yes"}

### Switch conversation languages {#switch-conversation-languages}

Continue the same conversation in another supported language without changing the interface language.

1. Ask in French for three benefits of personalization for customers.

   ![Coworker Chat answers a French question with three benefits of personalization for customers.](./assets/global-readiness/continue-conversation-in-french.png){zoomable="yes"}

1. Ask in Spanish to turn those three points into a short paragraph for a marketing team.

   The response switches to Spanish, while the input field label remains in French.

   ![Coworker Chat responds in Spanish to a followup request while the input field label remains in French.](./assets/global-readiness/switch-to-spanish.png){zoomable="yes"}

### Unsupported languages {#unsupported-languages}

Use a language from the supported language list when you interact with Coworker Chat.

<!-- Verification pending: The unsupported language test did not establish the expected error or fallback behavior. Confirm behavior before documenting an error message or continuation in the last supported language. Also confirm fallback for an unsupported initial account preference and preference persistence across new conversations. -->

## Language availability {#language-availability}

At general availability, all Coworker customers will have access to the supported languages. For information about access to Coworker itself, see [Enable Coworker Chat](/help/home.md#enable-coworker-chat).

<!-- Confirm final certified skills, exclusions, rollout conditions, and any required customer actions. Language availability is not a statement about regional hosting or data residency. -->

## Known limitations {#known-limitations}

Coworker Chat responds only in officially supported languages.

<!-- Complete before publication: Add confirmed limitations, content that remains English, deferred capabilities or skills, and workarounds. Do not interpret pending confirmation as an absence of limitations. -->

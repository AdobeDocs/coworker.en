---
title: Global Readiness in CX Enterprise Coworker
description: Learn about language support and global readiness in Adobe CX Enterprise Coworker. Explore supported languages, conversation behavior, and content localization.
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
hide: true
---

# Global readiness {#global-readiness}

Use Adobe CX Enterprise Coworker in your supported language to interact with Coworker Chat and translate content for target markets. Global readiness covers the product interface, multilingual conversations, and content localization.

>[!AVAILABILITY]
>
>This draft describes capabilities planned for the December 7, 2026 Global Readiness release. Final scope requires confirmation.

<!-- Draft: Keep hidden from navigation and search until technical approval and coordinated publication on December 7, 2026. -->

## Global readiness capabilities {#global-readiness-capabilities}

Use the following capabilities to work across languages and translate content for your audience.

| Capability | What you can do |
| --- | --- |
| Localized product experience | Use the Coworker interface in a supported language. |
| Multilingual conversations | Interact with Coworker Chat in a supported language and switch languages during a conversation. |
| Content localization | Translate text and rich text into supported target languages, optionally using brand guidelines and terminology. |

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

The planned interface and conversation language list includes 10 languages.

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

Content Localization has a separate [supported language list](#supported-translation-languages). Neither list establishes which translation pairs or locale variants are available.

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

## Content translation {#content-translation}

Use Content Localization to translate text and rich text into one or more languages by asking in everyday language. Your translations can reflect your brand's voice, tone, and approved terminology. Each translation includes a quality score to help you review it. Translations are not final until you accept them.

You can request several target languages in one conversation. Coworker checks the language pairs and asks for clarification when a target language has several variants.

### Supported translation languages {#supported-translation-languages}

The Content Localization skill supports the following 21 languages.

| Language |
| --- |
| Arabic |
| Brazilian Portuguese |
| Bulgarian |
| Croatian |
| Czech |
| Danish |
| English |
| French |
| German |
| Hindi |
| Hungarian |
| Italian |
| Japanese |
| Korean |
| Macedonian |
| Simplified Chinese |
| Spanish |
| Swedish |
| Traditional Chinese |
| Turkish |
| Ukrainian |

This list applies to Content Localization, not the product interface or Coworker Chat conversations. Supported translation pairs and locale variants require separate confirmation.

### Localization Profiles {#localization-profiles}

Use a [!UICONTROL Localization Profile] to apply your organization's translation guidelines and terminology. A profile contains [!UICONTROL Style Guidelines] for individual languages and a shared [!UICONTROL Terminology] glossary.

Choose whether to apply a profile or translate without one. A profile is optional, and Coworker asks which profile to use rather than selecting one for you.

The glossary must contain the source and target languages for its terms to apply. Locale variants also matter. A glossary entry for general French does not establish coverage for French for France.

You do not need additional permissions to manage profiles.

### Set up a profile {#set-up-localization-profile}

Ask Coworker to create a [!UICONTROL Localization Profile] or add guidelines to an existing profile.

1. Attach a PDF style guide and specify its language.

   Provide one style guide per language. You can also refer to a style guide you uploaded previously.

1. Specify an existing profile, or review the suggested name for a new profile.

1. Confirm the profile name and setup when Coworker asks.

   Coworker processes the style guide and activates the resulting **[!UICONTROL Style Guidelines]**. You can continue working and ask for the import status.

1. Attach a glossary when prompted, or skip it and add one later.

You can also start a profile with only a glossary. Uploading another style guide for a language replaces that language's guidelines after you confirm.

### Import a glossary {#import-glossary}

Prepare one complete glossary with every source language, target language, and locale variant you need. Use a TBX or [!DNL MultiTerm] export saved with the `.xml` extension, up to 100 MB. Rename a `.tbx` file to `.xml` before attaching it.

>[!IMPORTANT]
>
>Each import replaces the profile's entire glossary rather than adding terms. Merge separate glossaries into one complete file before importing.

1. Attach the glossary in your conversation and specify the **[!UICONTROL Localization Profile]** to update.

1. Review the current glossary and its languages when Coworker identifies what the import will replace.

1. Review the **[!UICONTROL Review the Terminology import]** form and correct any fields as needed.

1. Select **[!UICONTROL Approve and import]** to start the import.

   Your current glossary remains in use until the replacement is ready. You can continue working and ask for the import status.

1. Review Coworker's confirmation of the imported languages, concept and term counts, and replaced glossary.

### Update style guidelines {#update-style-guidelines}

Ask Coworker to show or update a profile's [!UICONTROL Style Guidelines] for a specific language.

- Add a rule by describing it and specifying the profile and language.
- Adjust the tone by describing the change, then confirm the proposed rule.
- Clear a category by naming it and confirming the change.

### Translate content {#translate-content}

Provide your source content and target languages, then choose how to translate and review the result.

1. Share the content you want to translate and specify your target languages.

   For example, ask Coworker to translate launch email copy into French for France and German for Germany.

1. Review the source language and target variants, and answer any clarification questions.

   Coworker checks whether the language pairs are supported before translating.

1. Tell Coworker whether to apply a **[!UICONTROL Localization Profile]** or translate without one.

1. Choose a profile that covers your languages if you requested custom guidelines and terminology.

1. Review each translation and its **[!UICONTROL Translation Quality Score]**.

   The result identifies the target language, source language, and profile used. The score includes category feedback where applicable. If the score is still pending, ask Coworker for it later.

1. Select **[!UICONTROL Accept]** to use the translation, or **[!UICONTROL Re-translate]** to request another version.

<!-- Workflow review: Verify Translation Quality Score, Accept, and Re-translate labels and behavior in the release environment. Capture a translation result and review controls after confirmation. Do not treat a successful demonstration as proof of availability for every customer or integration. -->

## Language availability {#language-availability}

For information about access to Coworker, see [Enable Coworker Chat](/help/home.md#enable-coworker-chat). Access to Coworker does not establish which localization capabilities are enabled for your organization.

<!-- Confirm customer eligibility, regions, rollout conditions, certified skills, integrations, and required customer actions. Do not claim universal language access until approved. Language availability is not a statement about regional hosting or data residency. -->

## Known limitations {#known-limitations}

Keep the following limitations in mind when translating content:

- Translation of images and videos is not supported.
- Translation quality scores are available only for translations generated by Content Localization, not translations created elsewhere.

<!-- Complete before publication: Confirm release-specific content boundaries, application integrations, content that remains English, deferred skills, and workarounds. Unsupported conversation language behavior remains unverified. -->

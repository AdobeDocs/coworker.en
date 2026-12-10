---
description: A step-by-step guide to generating an email campaign in Adobe CX Enterprise Coworker for teams, from writing prompts to reviewing and exporting your campaign.
title: Create an Email Campaign
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
---
# Create an email campaign {#create-an-email-campaign}

Learn how to generate and review complete email campaigns in minutes.

## Before you start

Make sure you have:

* An active Adobe CX Enterprise Coworker for teams account ([sign up here](https://coworker-campaigns.experience.adobe.com/){target="_blank"} if you have not already).

* Your brand added under **Context** > **Brands**.

* (Optional but recommended) An HTML email template uploaded under **Context** > **Email templates**.

* An audience CSV ready to upload.

* A clear idea of your campaign goal (for example, "win back lapsed customers," or, "invite trial users to a webinar.").

## Step 1: Start a new chat

From the home page, you have three ways to begin:

**Option one**: Type a prompt in the central prompt bar.

_When to use: When you know exactly what you want._

**Option two**: Pick a ready-made template from the **Campaign templates** section below the prompt bar.

_When to use: When you are not sure what you want._

**Option three**: Use a "Help me prompt" option from the drop-down in the prompt bar to have Coworker for teams guide you through writing your prompt.

_When to use: When you may have an idea what you want, but would like a little help (or, use "Surprise Me" to be surprised)._ 

![Home screen showing the three different options to get started](./assets/create-an-email-campaign-1.png){width="800" zoomable="yes"}

## Step 2: Create your prompt

A strong Coworker for teams prompt includes:

* The campaign goal (what you are trying to achieve).
* The audience (who it is for, or where the audience data is coming from).
* The format and structure (number of emails, cadence, tone).
* Brand or context cues (references to your brand, product, or campaign).

Example:

`"Create a single-touch win-back email campaign for customers who bought last year but haven't returned. Use the CSV I am uploading. Make sure the content feels seasonal."`

>[!TIP]
>
>For more examples, see the _Use cases_ article.

>[!NOTE]
>
>If you already have a Campaign Brief, upload it along with your prompt as  additional context for the plan that it will generate for you.

![Typing in your own prompt](./assets/create-an-email-campaign-2.png)

When you have your prompt ready, click the up-arrow icon. Coworker for teams will then:

* Generate a structured campaign strategy.
* Ask for your target audience, which will also be used for content personalization.
* Draft personalized email content for each step.
* Dynamically build the journey along the way.
* Assemble it all on a single campaign board.

## Step 3: Update your audience

Audiences are uploaded via CSV. All audiences are specific to their respective campaigns (they are not stored anywhere else in your environment at this time).

1. After submitting your prompt, Coworker for teams (usually) generates a sample audience for you. If it does not, it  prompts you to import an audience.

1. Import your own audience by uploading a CSV file, or by bringing in data from an available connector.

   >[!NOTE]
   >
   >While Coworker for teams lets you proceed building your campaign using a sample audience, you must add a real audience to launch your campaign.

   >[!IMPORTANT]
   >
   >Exclude any contacts you do not want to email (unsubscribed users, internal addresses, test accounts) before uploading. While we will progressively enable the functionality to exclude specific users or add attributes during the course of the trial, it is not immediately available from the launch date.

## Step 4: Review and refine Campaign Assets

To make changes to your email, scroll to the right. Under _Campaign Assets_, click **Open editor**. 

![](./assets/create-an-email-campaign-3.png)

There are two ways to update your content.

* Manually make any desired changes by selecting various sections in the email (for example: replace the subject line, update an image, etc.).

-or-

* Use the conversational interface to make changes by talking directly to Coworker for teams. Some examples include:

  * "Make the subject line more urgent."
  * "Shorten the body copy."
  * "Make the call to action stronger."

Click **Sender Settings** to use the AI buttons to help refine your email's subject or preheader. 

![](./assets/create-an-email-campaign-4.png){width="600" zoomable="yes"}

>[!TIP]
>
>Press the escape key any time you are in a Coworker for teams editor or dialogue (campaigns, journey, etc.) to quickly exit.

### Actions in the Editor

**Desktop and Mobile view**

Select the mobile or desktop icon to see how your email renders in each format and make changes as needed.

![](./assets/create-an-email-campaign-5.png)

**Version history**

Click the Version history icon to review all previous versions of your email, and revert to one if desired.

![](./assets/create-an-email-campaign-6.png)

**Generate images and text**

Select an image or body of text and click the AI icon to generate or regenerate the content. 

**Images**: Enter a prompt to have an image created or edited for you.

![](./assets/create-an-email-campaign-7.png)

**Text**: Make text shorter or longer, update its tone, or have it completely rewritten. You can also enter custom instructions.

![](./assets/create-an-email-campaign-8.png)

**Edit images in Adobe Express**

Use Adobe Express to edit your images in Coworker for teams. You can use it with or without a license.

![](./assets/create-an-email-campaign-9.png)

**Users with a license**: You have full access to the Adobe Express Web editor, enabling you to adjust asset settings, generate content with Firefly, add text, and apply additional customizations. For full details, refer to [Adobe Express documentation](https://helpx.adobe.com/express/web.html).

**Users without a license**: You can use any of the following tools:

* Resize Image
* Remove Background
* Crop Image
* Convert to JPEG or PNG

## Step 5: Send a test email

Before launching, send the campaign to yourself so you can review it in a real inbox. Use this option to ensure the email is rendering the way you want, the links are working, any personalization is accurate, etc.

>[!NOTE]
>
>At this time, you can only send a test email to yourself, and only one at a time.

![](./assets/create-an-email-campaign-10.png)

## Step 6: Launch your campaign

You are now ready to [launch your campaign](/help/coworker-for-teams/launch-manage-campaign.md#launch-a-campaign).

## FAQ

**Why does the first response take so long?**

It is generating an entire campaign for you, including the strategy, the audience you require, the workflow, etc. The average time of the first response with your content generated is typically around one minute.

**What do I do if the Coworker for teams output isn't quite right?**

Click the feedback icon in the header and let us know so we can improve the platform.

**Can I edit emails directly, or only via chat?**

You can do both.

**How do I save a campaign without launching it?**

All campaigns are auto-saved. If you need access to recent conversations, they are available in the window on the left (under **Chats** if you have not built out your campaign, under **Campaigns** if you have).

**Is there a file size limit for my CSV upload?**

Yes, the size limit is 8MB.

**What if my audience CSV returns errors?**

Make sure your CSV file does not contain "rich" hidden characters.

**How do I share a draft campaign with a teammate for review?**

There is no "share" button at this time. However, you can download the content as HTML, or export it as a PDF or Word doc.

**Does Adobe preserve credentials on images?**

Yes, exporting or downloading preserves your content credentials, and any email landing in the end user inbox (either by sending a test email or launching a campaign) preserves content credentials. [Learn more](/help/coworker-for-teams/c2pa-metadata.md)

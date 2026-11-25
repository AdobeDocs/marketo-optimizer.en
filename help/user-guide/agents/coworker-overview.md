---
title: Overview of CX Enterprise Coworker in Adobe Marketo Optimizer
description: Learn how CX Enterprise Coworker uses Marketo Optimizer skills to create and adapt programs, check AI-decisioning readiness, and call MCP tools.
autotag-review: '2026-11-24T22:43:00.917Z'
TQID: https://experienceleague.adobe.com/V4Kww-NcdfbFxXqWrs7mPq7UYu8AREqDgyfvlMnlURM
product_v2:
  - id: a8deb403-4b0c-4f5a-95c6-5e5bedc292ed
    internal-label: Marketo Optimizer
feature_v2:
  - id: 1650dadf-b034-5ac9-a309-77ad1e2f5035
    internal-label: Chat Interface
  - id: 5229c72e-d79b-574f-a03e-5c4bf48172c3
    internal-label: AI Decisioning
  - id: a29661b8-f7a4-53d1-a9ac-fdec08c092e4
    internal-label: Programs
subfeature_v2:
  - id: b9e5c7f3-be30-563c-9e41-cc8ea76e2fee
    internal-label: Skills
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
---

# [!DNL CX Enterprise Coworker] in [!DNL Adobe Marketo Optimizer] {#coworker-overview}

[!DNL CX Enterprise Coworker] Chat is a conversational interface for completing tasks in [!DNL Adobe Marketo Optimizer]. Describe a goal in plain language, and [!DNL Coworker] plans the tasks, executes them in [!DNL Marketo Optimizer], validates the results, and provides the finished work for your approval.

[!DNL Coworker] uses skills built for [!DNL Marketo Optimizer] to guide you through common marketing operations tasks: creating a new program, adapting an existing [!DNL Marketo Engage] program, and checking whether your data is ready for AI decisioning.

[!DNL Coworker] respects your organization's existing [[!DNL Marketo Optimizer] permissions](../start/permissions-reference.md). You can only take actions that you are already permitted to take, and administrators control when you have write access. [!DNL Coworker] is part of the Adobe ecosystem and is not limited to [!DNL Marketo Optimizer].

For more information, see:

* [[!DNL Adobe CX Enterprise Coworker] chat overview](https://experienceleague.adobe.com/en/docs/coworker/content/chat/overview)
* [Chat interface in [!DNL Marketo Optimizer]](./chat-interface.md)
* [[!DNL Coworker] skills in [!DNL Marketo Optimizer]](./skills.md)

## [!DNL Marketo Optimizer] skills in [!DNL CX Enterprise Coworker] {#skills}

Use the following product-specific skills to create and adapt programs or assess data readiness.

| Skill | What it helps you do | Example request |
| --- | --- | --- |
| `program-creation-marketo-optimizer` | Create a [!DNL Marketo Optimizer] marketing program end to end. [!DNL Coworker] guides you from your goal through to a built program. | Upload a campaign brief, then ask: _Create a program using the attached brief._ |
| `adapt-program-marketo-optimizer` | Adapt, migrate, or convert an existing [!DNL Marketo Engage] program into a [!DNL Marketo Optimizer] program. | _Adapt our Q3 Enterprise Webinar Nurture program from [!DNL Marketo Engage] into [!DNL Marketo Optimizer]._ |
| `ai-decisioning-health-marketo-optimizer` | Report whether your tenant's data is ready for AI decisioning, covering story coverage, trait richness, and persona coverage. | _What data is used for AI decisioning?_ |

### Example program creation prompt {#program-creation-prompt}

Upload a brief or describe the program directly. Include the audience, journey, content, and settings that you want [!DNL Coworker] to use.

The diagram summarizes the prompt sections in the example below. It shows how to organize the request, not the order in which people move through the journey.

![Eight program creation prompt sections: program goal, audience, journey with intent-based invitations, email content, LinkedIn activation, registration handling, post-event follow-up, and settings.](./assets/coworker-program-creation-prompts.svg){width="800" zoomable="yes"}

Expand each section to view the example prompt.

+++Program goal

_Create a B2B marketing program named Experience Cloud Leadership Forum - AI-Powered Experience Summit, running August 3 to December 3, using Email and LinkedIn. The event is at Bay Area Innovation Center at 9:00 AM. Start the journey immediately._

+++

+++Audience

_Target people with any product intent for Experience Cloud and an engagement score greater than 1. Exclude unsubscribed and marketing-suspended profiles._

+++

+++Journey

_Use Next Best Path to split the audience by High, Medium, and Low Experience Cloud intent. Send personalized email invitations tailored to each intent level. Merge paths and wait two days. Check email opens, clicks, content engagement, and registrations. Send an agenda preview to engaged members; activate non-engaged members on LinkedIn and wait two days. Merge engaged paths and send a final registration reminder 10 days before the event. Enable Send Time Optimization for all emails._

+++

+++Email content

_Create three emails: Executive Invitation (6 weeks before the event), Agenda Preview (six weeks before the event), and Final Registration Reminder (10 days before the event). Include relevant subject lines, preheaders, calls to action (Reserve My Seat, View Agenda, Complete Registration), and AI-personalized content using Person Story, Persona Classification, Industry, Solution Interest, Recent Engagement, and Experience Cloud intent. Include a venue image in the invitation but no banner in the agenda preview._

+++

+++LinkedIn

_Target non-engaged members with sponsored content promoting customer experience transformation and AI personalization._

+++

+++Registration

_Immediately exit registered members from the invitation journey and send an executive preparation email with AI-generated discussion topics, a personalized agenda, venue details, recommended sessions, and a calendar link._

+++

+++Post-event

_Route attendees to the Experience Cloud Leadership Follow-Up Program with a recap, recordings, resources, and sales qualification review. Send no-shows summit highlights, on-demand content, and future event invitations._

+++

+++Settings

_Set my.replyToEmail to `events@example.com` and my.senderName to Experience Cloud Events. Use a reusable template where only city, venue, keynote topics, and industry focus change._

+++

For more information about preparing a brief, see [Create a program from a brief](./program-from-brief.md).

## Example use cases {#use-cases}

### Create a program after checking data readiness {#check-readiness-create-program}

A marketing operations lead wants to know that the tenant is ready for AI decisioning before building a new account-based program.

1. To review story coverage, trait richness, and persona coverage, run the [AI-decisioning health check](./ai-decisioning-health.md). For example, ask: _Show me Marketo data leveraged for AI decisioning._
1. Address any gaps that the report identifies.
1. Upload a campaign brief and ask: _Create a program with the attached brief._
1. Review and approve the program when [!DNL Coworker] presents the result.

The outcome is a readiness report that identifies deficiencies, followed by a program built on data that can support AI decisioning.

### Move an existing [!DNL Marketo Engage] program into [!DNL Marketo Optimizer] {#adapt-program}

A demand generation team wants a proven program running in [!DNL Marketo Optimizer] without manually rebuilding it.

1. Name the [!DNL Marketo Engage] program to be adapted. For example: _Adapt the Q3 Enterprise Webinar Nurture program from [!DNL Marketo Engage] into [!DNL Marketo Optimizer]._
1. [!DNL Coworker] maps the program to [!DNL Marketo Optimizer] constructs and flags anything that does not convert.
1. Review the result and approve it.

The outcome is a converted program for your review, plus a list of items that need a manual decision.

## [!DNL Marketo Optimizer] MCP tools {#mcp-tools}

[!DNL Coworker] skills call the following 37 tools on the [!DNL Marketo Optimizer] Model Context Protocol (MCP) server. Each tool name carries the prefix `marketo-optimizer__`.

This reference covers tools documented by registered skills, including supporting skills used during a workflow. It does not indicate deployment status or usage frequency. Skill names in this table follow the tool reference and can differ from the product-specific skill names listed above.

| Tool | Skills | Purpose |
| --- | --- | --- |
| `marketo-optimizer__get_workspace_root_tree` | `program-creation-marketo-optimizer` | Find the workspace Zone or named subfolder for a new program. |
| `marketo-optimizer__create_program` | `program-creation-marketo-optimizer` | Create a program in the confirmed Zone or folder. |
| `marketo-optimizer__list_programs` | `program-creation-marketo-optimizer`, `landing-page-authoring` | Browse programs or find where to file a landing page. |
| `marketo-optimizer__get_program` | `program-creation-marketo-optimizer` | Read a program by ID. |
| `marketo-optimizer__update_program` | `program-creation-marketo-optimizer` | Update program metadata, such as its name. |
| `marketo-optimizer__create_program_token` | `program-creation-marketo-optimizer` | Create or correct an approved program token. |
| `marketo-optimizer__list_program_tokens` | `program-creation-marketo-optimizer` | Read a program's resolved tokens. |
| `marketo-optimizer__create_dynamic_people_list_with_rules` | `program-creation-marketo-optimizer` | Create a program-linked people list and generate audience rules from a description. |
| `marketo-optimizer__list_people_journeys` | `adapt-program`; channel plugin shared reference | Check for a destination journey name collision, find an existing journey after an unclear result, or browse journeys for channel work. |
| `marketo-optimizer__create_person_journey` | `program-creation-marketo-optimizer`, `adapt-program`, `channel-content-authoring` | Create a program-linked journey, start an adapted journey, or create a missing journey for an email channel. |
| `marketo-optimizer__get_person_journey` | `program-creation-marketo-optimizer`, `adapt-program`; channel plugin shared reference | Read a journey or its canvas, verify staged edits, or look up a journey for channel work. |
| `marketo-optimizer__update_person_journey` | `adapt-program` | Append one approved build step at a time to the destination journey. |
| `marketo-optimizer__run_person_journey_simulation` | `program-creation-marketo-optimizer` | Validate a journey flow without publishing. |
| `marketo-optimizer__run_program_qa` | `program-creation-marketo-optimizer` | Run a read-only readiness check on the program and its journeys. |
| `marketo-optimizer__create_channel` | `channel-content-authoring`; `program-creation-marketo-optimizer` and `image-to-html` through handoff | Create and link a channel. For email, the first call lists templates; the second uses the selected template to create and link the email. |
| `marketo-optimizer__get_channel` | `channel-content-authoring` | Read a channel, optionally including its email subject and HTML. |
| `marketo-optimizer__list_channels` | `channel-content-authoring` | Browse channels by type, optionally filtered by name. |
| `marketo-optimizer__update_channel_content` | `channel-content-authoring`; `image-to-html` through handoff | Update an email's subject or HTML, including applying converted HTML. |
| `marketo-optimizer__image_to_html` | `image-to-html` | Start an asynchronous email design conversion and retrieve the editable HTML. |
| `marketo-optimizer__list_asset_library_images` | `landing-page-authoring` | Search for replacement images for landing-page slots. |
| `marketo-optimizer__add_asset_to_program_or_folder` | `landing-page-authoring` | Register a new landing page in the selected Optimizer program or folder. |
| `marketo-optimizer__get_person_story` | `personalization-engine-health` | Read one person's personalization story by numeric ID. |
| `marketo-optimizer__get_persona_story` | `personalization-engine-health` | Read the story for an exact persona name. |
| `marketo-optimizer__run_arbitration` | `personalization-engine-health` | Re-score and re-select journeys for qualifying people after explicit confirmation. |
| `marketo-optimizer__get_arbitration_summary` | `personalization-engine-health` | Read summary statistics for the latest arbitration run. |
| `marketo-optimizer__get_arbitration_decisions` | `personalization-engine-health` | Read per-person decisions from the latest arbitration run. |
| `marketo-optimizer__get_ai_decisioning_health_summary` | `ai-decisioning-health` | Fetch the overall tenant-readiness report. |
| `marketo-optimizer__get_persona_distribution` | `ai-decisioning-health` | Report persona counts and percentages. |
| `marketo-optimizer__get_people_without_personas` | `ai-decisioning-health` | Report the number and share of people without a persona. |
| `marketo-optimizer__get_person_story_attribute_coverage` | `ai-decisioning-health` | Measure trait-category coverage and identify populated fields. |
| `marketo-optimizer__get_person_story_data_completeness` | `ai-decisioning-health` | Report story richness, completeness, and variation by persona. |
| `marketo-optimizer__get_person_story_coverage` | `ai-decisioning-health` | Report story coverage, trends, and pending generation. |
| `marketo-optimizer__get_personalization_story_pipeline_status` | `ai-decisioning-health` | Read pipeline status, run history, and reported duration. |
| `marketo-optimizer__get_person_story_refresh_backlog` | `ai-decisioning-health` | Count stories awaiting refresh because source data changed. |
| `marketo-optimizer__get_person_intent_signal_coverage` | `ai-decisioning-health` | Measure product-intent, keyword-intent, and activity coverage. |
| `marketo-optimizer__get_person_story_activity_coverage` | `ai-decisioning-health` | Report captured engagement fields and aggregate activity trends. |
| `marketo-optimizer__get_person_audience_membership_distribution` | `ai-decisioning-health` | Report the average and distribution of audience memberships per person. |

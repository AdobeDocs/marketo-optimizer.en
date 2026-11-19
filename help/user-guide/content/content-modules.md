---
title: Content Modules
description: Learn how to add and customize modules for emails, landing pages, visual fragments, and email templates. Use prepared layouts to build consistent content designs.
feature: Content Design Tools
role: User
product_v2:
  - id: a8deb403-4b0c-4f5a-95c6-5e5bedc292ed
    internal-label: Marketo Optimizer
---
# Content modules

Use modules in [!DNL Adobe Marketo Optimizer] to assemble content from prepared layouts. Each module combines [structure](./structure-components.md) and [content components](./content-components.md) with default content that you replace with your own text, images, and links.

Unlike individual content components, modules provide complete sections like headers, banners, cards, and footers. Add a module to the canvas, then customize its components instead of building each section from an empty space.

Modules are different from [visual fragments](./fragments.md). A module becomes part of the content that you are designing. A visual fragment is a saved content asset that you can reuse across emails and email templates.

## Supported content types

Use the **[!UICONTROL Modules]** tab in the visual design space for any of the following content types:

| Content type | Open the visual design space |
| --- | --- |
| Email | [Create or edit email content](./email-authoring.md). |
| Landing page | [Create or edit a landing page](./landing-page-design.md). |
| Visual fragment | [Create or edit a fragment](./fragment-authoring.md). |
| Email template | [Create or edit an email template](./templates-create.md#build-new). |

>[!NOTE]
>
>Landing page templates are not currently available.

![Modules categories displayed next to the visual design canvas](../../assets/modules-left-panel.png){width="600" zoomable="yes"}

## Add and customize modules

Start with a module that matches the section you want to create, then adapt its content and styling.

1. Open your email, landing page, visual fragment, or email template in the visual design space.

   At the left of the canvas, the **[!UICONTROL Modules]** tab is displayed by default.

1. To review the available layouts, expand a category.

   You can also use the search field to find a module by name.

1. Drag a module onto the canvas.

   ![The modules list is filtered by search, and a module is dragged onto the canvas.](../../assets/modules-search-drag.png){width="600" zoomable="yes"}

1. Review the elements within the module.

   Each module includes default content that you can edit. Click the _Navigation tree_ icon ( ![Navigation tree icon](../assets/do-not-localize/icon-navigation-tree.svg) ) to the left of the canvas to display the structure and elements in the module.

   ![The navigation tree displays the structure and elements of the selected module.](./assets/modules-navigation-tree.png){width="600" zoomable="yes"}

1. Select an element in the module to customize it.

   You can replace the default text, choose images from your assets, and update links for your content.

   Use the **[!UICONTROL Settings]** and **[!UICONTROL Styles]** tabs to adjust the selected component.

   ![Text component selected in the module with Styles options displayed](../../assets/modules-select-element-styles.png){width="600" zoomable="yes"}

1. To add another element, select the **[!UICONTROL Components]** tab and drag a [content component](./content-components.md) into the module.

   If you add a component to the module structure, it inherits the module styling by default. Adjust its styles as needed.

   ![A text component dragged to the module structure with formatted placeholder text displayed](./assets/modules-select-element-add-component.png){width="800" zoomable="yes"}

1. Select **[!UICONTROL Save]** to save your changes.

>[!NOTE]
>
>When a brand theme is applied to email content, modules inherit its styles. Choose the styling mode when you [design an email from scratch](./email-authoring.md#design-from-scratch).

## Module categories

Expand a category to choose a layout variant. Variants provide different arrangements of the section content, such as layouts with one, two, or three columns.

| Category | Use |
| --- | --- |
| [!UICONTROL Headers] | Introduce your content with a logo, navigation links, and introductory text. |
| [!UICONTROL Hero] | Highlight an announcement or promotion with a banner section. |
| [!UICONTROL Testimonial] | Present customer quotes in a styled section. |
| [!UICONTROL Cards] | Arrange products, articles, or other content items in a grid. |
| [!UICONTROL Teams] | Introduce team members, authors, or speakers with photos, names, and roles. |
| [!UICONTROL Footers] | Finish your content with navigation links, social links, and legal text. |

Replace default links and text with content appropriate for your channel. For marketing emails, include an opt-out link and [check email alerts](../marketing/email-channel.md#alerts) before publishing the email.

## Reuse customized module content

To build reusable module content, [create a visual fragment](./fragments.md#create-fragments) and add and customize modules in the fragment design space. Save and publish the fragment to make it available for use in emails and email templates.

Then [insert the fragment](./fragments.md#add-to-content) into other emails or email templates.

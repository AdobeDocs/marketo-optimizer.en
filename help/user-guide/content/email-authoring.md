---
title: Email Content
description: Learn how to compose and design email content in Adobe Marketo Optimizer using the visual canvas, drag-and-drop tools, HTML import, and reusable templates.
TQID: 'https://experienceleague.adobe.com/uNzBQk1fXPZchQna577-bUQtqRRRiqEVPI3jzZKgGKw'
product_v2:
  - id: a8deb403-4b0c-4f5a-95c6-5e5bedc292ed
    internal-label: Marketo Optimizer
feature_v2:
  - id: 3cf5f37e-e87e-5179-812b-53ce05d7eebb
    internal-label: Setup
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Email content authoring

In [!DNL Adobe Marketo Optimizer], the email design space provides a visual canvas where marketers compose email. The email design tools in the left and top panels (structures, content components, templates, fragments, and more) support building from scratch with drag and drop. You can also choose to start from a template, paste raw HTML, or assemble messages from reusable visual fragments.

>[!PREREQUISITES]
>
>Email authoring requires the following [permissions](../start/permissions-reference.md):
>
>* **[!UICONTROL View B2B Emails]** - Required to view email messages.
>* **[!UICONTROL Manage B2B Emails]** - Required to create, edit, and delete email messages.

In [!DNL Marketo Optimizer], an email is an independent asset that you [create in a program or folder](../marketing/email-channel.md#create-email-from-programs), and then [publish and select in a journey](../marketing/email-channel.md#lifecycle). First you define the _Properties_ and _Actions_. Then you define the content.

Click **[!UICONTROL Edit email body]** to launch the email body design space, where you can choose how you want to design your email from the following options:

* [Design your email from scratch](#design-from-scratch) using the visual design interface. Build the email layout component by component using drag-and-drop on a blank canvas. This method is best for creating new templates or one-off emails.

* [Import existing HTML content](#import-html-content) into the code editor or work side-by-side with the visual canvas.

* [Select an existing template](#templates) from a list of built-in or custom email templates. This method is best for repeatable email use cases.

<!-- * Upload a design prototype (JPG, PNG, PDF, or Figma export) and have Coworker convert it into a responsive HTML email. (Image to HTML (Img2HTML) -->

![Create your email page](./assets/email-design-create-your-email.png){width="800" zoomable="yes"}

## Email design tools {#email-design-tools}

* **Top toolbar:** Save, Back, Switch to code editor, preview controls.
* **Left panel:** Modules (prepared sections), Structures (column layouts), Contents (text, button, image, divider, social, HTML), Fragments, Templates, Navigation tree (DOM-style hierarchy of the email).
* **Center canvas:** WYSIWYG editor with desktop and mobile preview.
* **Right panel:** Settings and styles for the currently selected component, including content properties, background, border, padding, and personalization.

>[!BEGINSHADEBOX]

## Email design best practices {#design-best-practices}

Following HTML and CSS best practices helps ensure consistent rendering across email clients.

| Approach | Guidance |
| -------- | -------- |
| **Recommended** | Static, table-based layouts · HTML tables and nested tables · Template widths of 600–800 px · Simple inline CSS · Web-safe fonts |
| **Use with care** | Background images (limited client support) · Custom web fonts (always define a fallback font) · Layouts wider than 800 px · Image maps |
| **Avoid** | JavaScript, iframes, or Flash · Embedded audio or video · HTML forms · Div-based layouts |

>[!NOTE]
>
>Email content must also meet applicable digital accessibility requirements. Structure headings logically, provide alt text for all images, and verify color contrast in both light and dark modes.

>[!ENDSHADEBOX]

## Design your email from scratch {#design-from-scratch}

Use the visual content design space to define the structure and content of the email. By adding and moving structural components with simple drag-and-drop actions, you can design the layout and organization of the email content within seconds.

1. From the _[!UICONTROL Create your email]_ page, select the **[!UICONTROL Design from scratch]** option.

1. In the _[!UICONTROL Create email]_ dialog, choose the type of email content that you want to author.

   * **[!UICONTROL Use Themes]** - Choose this option to create the email in _Theme mode_. In this mode, you can use a defined brand theme to streamline the content authoring process and make sure that the design aligns with defined standards.

   * **[!UICONTROL Manual Styling]** - Choose this option to create the email in _Manual mode_. In this mode, you manually set the styling for all structure and content components that you add to the blank canvas.

   ![Create your email dialog](./assets/email-design-create-your-email-dialog.png){width="450"}

1. [Add modules](#add-modules) or [structure and content components](#structure-content) in the canvas.

1. [Review and update links](#preview-and-edit-linked-urls).

1. [Test the email](#check-and-test-the-email).

When you are satisfied with the content, click **[!UICONTROL Save]**.

## Import existing HTML content {#import-html-content}

Imported content can be:

* An HTML file with an incorporated style sheet
* A .zip file that includes an HTML file, the style sheet (.css), and images

   >[!NOTE]
   >
   >There are no constraints on the .zip file structure. However, references must be relative and fit with the tree structure of the .zip folder. The images are always uploaded to the [assets repository](./digital-asset-management.md).

_To import a file containing HTML content:_

1. From the design home page, select the **[!UICONTROL Import HTML]** option.

1. Drag and drop the HTML or .zip file containing your HTML content and click **[!UICONTROL Import]**.

![import html content in a zip file](assets/email-import-zip-file.png){width="500"}

>[!NOTE]
>
>Using a `<table>` tag as the first layer in an HTML file can cause style loss, including background and width settings in the top layer tag.

You can personalize the imported content as needed with the visual email editor tools.

## Select a template {#templates}

When you open the email design space, use the **[!UICONTROL Select design template]** section to start from a built-in sample template or a saved custom template. See [Use a template in an email](./templates.md#use-in-journey) for the full workflow.

You can choose from:

* **Sample templates** - Built-in email templates provided by Adobe.
* **Saved templates** - Custom templates that you created from scratch or saved from existing email content.

>[!BEGINTABS]

>[!TAB Saved templates]

On the _[!UICONTROL Create your email]_ page, the _[!UICONTROL Sample templates]_ tab is selected by default. To use a custom template, select the **[!UICONTROL Saved templates]** tab.

>[!NOTE]
>
>Saved templates can have governance (content locking) settings applied to one or more components. The visual design space provides guidelines about locked components when you [author an email from a governed template](./template-content-governance.md).

The list displays all email templates created in the current sandbox. You can sort them by **[!UICONTROL Name]**, **[!UICONTROL Last modified]**, and **[!UICONTROL Last created]**.

![Choose a saved template](./assets/templates-design-saved-sort-by.png){width="800" zoomable="yes"}

Select the template that you want from the list to display a preview. In preview mode, use the right and left arrows to navigate between templates in the selected category (sample or saved).

![Preview the saved template](./assets/templates-design-saved-preview.png){width="800" zoomable="yes"}

When the preview matches what you want to use, click **[!UICONTROL Use this template]** at the top right of the preview window.

This action copies the content into the visual email design space, where you can edit it as needed.

>[!TAB Sample templates]

[!DNL Adobe Marketo Optimizer] provides a selection of built-in templates that you can use to create emails and email templates.

![Choose a template provided by Adobe](./assets/templates-design-samples.png){width="800" zoomable="yes"}

>[!ENDTABS]

## Add modules {#add-modules}

{{$include /help/_includes/content-design-modules.md}}

## Add structure and content {#structure-content}

Use the visual email editor to build out your email message. Add a preheader, structure the layout with columns and dividers, then populate those structures with content components such as images, buttons, and text. You can also apply custom CSS for advanced styling and preview how the design renders in dark mode.

### Define the body settings {#body-settings}

The body settings define the preheader, document title, and document language for the email. Configure this metadata in the email design space, separately from the email subject line.

1. Select **[!UICONTROL Body]** in the left navigation tree, and then select the **[!UICONTROL Settings]** tab in the right panel.

   ![Body settings in the right panel](./assets/email-body-settings.png){width="800" zoomable="yes"}

1. Complete the following fields:

   * **[!UICONTROL Preheader]** - Enter the snippet of text that appears after the subject line in inbox previews.

     >[!TIP]
     >
     >Keep your preheader between 40 and 100 characters. It should complement the subject line (not repeat it) and give the recipient an extra reason to open the email.

   * **[!UICONTROL Document title]** - Enter a title for the email HTML document. This is separate from the email subject line.

   * **[!UICONTROL Document language]** - Specify the language of the email document.

   You can click the _Add personalization_ ( ![Add personalization icon](../assets/do-not-localize/icon-personalization-field.svg) ) icon next to a field to insert [personalization tokens](#personalize-content).

### Dark mode {#dark-mode}

Dark mode rendering is supported via CSS `prefers-color-scheme` media queries. The email design tools include a dark mode preview and options to define custom styling for supporting email clients — helping you validate that text remains readable, logos are visible, and brand colors hold up against dark backgrounds.

For detailed guidance on previewing, configuring custom dark mode settings, email client support, and testing best practices, see [Dark mode for email content](./email-dark-mode.md).

### Add structure and content components {#components}

Build your email layout by adding [structure components](./structure-components.md) and [content components](./content-components.md) to the canvas.

Drag items from the **[!UICONTROL Structures]** and **[!UICONTROL Contents]** sections in the left panel, then configure each component in the _[!UICONTROL Settings]_ and _[!UICONTROL Styles]_ tabs on the right.

![Drag and drop structural components and content elements into the page](./assets/content-components-add.png){width="700" zoomable="yes"}

### Add custom CSS {#custom-css}

You can add custom CSS directly in the email design space for advanced styling beyond standard component settings. It is a best practice to add this highest-level styling before you include content components, such as images, buttons, and text.

See [Add custom CSS for your content](./design-custom-css.md) for steps, syntax rules, and troubleshooting.

>[!NOTE]
>
>If your email message is designed using a [template with locked content](./template-content-governance.md), you cannot add custom CSS to your content. The button label changes to **[!UICONTROL View custom CSS]** and any custom CSS already present in the content is read-only.

### Add fragments {#visual-fragments}

A visual fragment is a reusable design component that can be referenced by multiple content assets across [!DNL Marketo Optimizer]. It is usually a block of content that can be pre-created and quickly inserted to make authoring quicker and more consistent.

The following example outlines steps to add fragments as you author your content.

1. To open the fragments listing, select the _Fragments_ icon ( ![Fragments icon](../assets/do-not-localize/icon-fragments.svg) ).

   You can:

   * Sort the listing.
   * Browse, search, or filter the listing.
   * Switch between thumbnail and list views.
   * Refresh the list to reflect any of the recently created fragments.

   ![Select a fragment from the list](assets/visual-designer-fragments.png){width="700" zoomable="yes"}

1. Drag and drop any of the fragments into the structural component.

   The editor renders the fragment within the section/element of the email structure.

   The content of the fragment is dynamically updated within the structure to preview how the fragment renders in your email.

<!-- 
>[!BEGINSHADEBOX]

**Editable fields in customizable fragments**

A visual fragment can include editable fields that you can customize. Custom fields allow you to modify parameters when you incorporate the fragment into your content and create a tailored experience without affecting the original fragment. The fragment author can design the fragment for customization of text, image, and button components. If an included fragment contains components with editable fields, you can change the default values to customize it for your content.

1. Select the fragment component.

   The Settings displayed on the right include editable fields with the default values.

   ![Change fragment component parameters](assets/fragment-editable-fields-displayed-design.png){width="700" zoomable="yes"}   

1. Change any editable field as needed.

>[!ENDSHADEBOX]
-->

After the email is saved, it appears in the fragment details page when you select the _[!UICONTROL Used By]_ tab in the summary.

### Add image assets {#insert-image}

When [!DNL Marketo Optimizer] is provisioned, the existing Marketo Design Studio assets are available in the email design space. You can browse and insert these images into your emails directly from the asset picker.

>[!IMPORTANT]
>
>Asset availability in [!DNL Marketo Optimizer] is based on a **one-time copy** of your assets from Marketo Design Studio. Modifying assets in Marketo Engage after the initial copy is **not** reflected in [!DNL Marketo Optimizer]. You can also upload image assets directly from the visual design space or the [Assets library](./digital-asset-management.md).

Supported image file types:

* **Fully supported** (visible in picker, embeddable inline): JPG, PNG, GIF, WebP.
* **Accessible with caveat**: SVG (with a warning that some email clients do not render SVG).
* **Not supported in this Beta release:** TIFF, PDF, DOCX, XLSX, PPTX, CSS, JS, HTML, TXT, binary files, PSD, AI, INDD.

In the visual content design space, select the _Assets_ ( ![Assets icon](../assets/do-not-localize/icon-assets-me.svg) ) icon in the left navigation bar. From the asset selector, you can directly select assets stored in the Assets library.

* Add a new asset by dragging and dropping the image asset into a structure component.

   ![Drag an internal asset onto the canvas and adjust the settings](./assets/content-design-add-asset.png){width="800" zoomable="yes"}

* Replace an existing image asset by selecting it on the canvas and clicking **[!UICONTROL Select Asset]** in the image source tools.

   ![Select an asset from the source library](./assets/content-design-select-an-asset.png){width="600" zoomable="yes"}

For more information about using assets, see [_Use assets for content authoring_](./digital-asset-management.md#assets-authoring).

### Navigate the layers, settings, and styles {#navigation-layers}

Use the navigation tree to select components and columns, then adjust their settings and styles in the right panel. See [Navigation tree](./structure-components.md#navigation-tree).

### Personalize content {#personalize-content}

[!DNL Marketo Optimizer] uses Handlebars syntax for personalization. Tokens are replaced at send time with values from each recipient's profile data. There are multiple places where you can use personalization in an email:

* **Subject line** — most common personalization point.
* **Body metadata** — set inside the visual canvas; supports profile attribute tokens.
* **Email body text** — first names and other profile attributes inserted inline.
* **Button URLs** — append per-recipient parameters.

>[!NOTE]
>
>Only profile attributes are available in the Personalization Editor in this Beta release.

_To add personalization:_

1. In the email design space (or on the email properties page for the subject line), click the field where you want to insert a token.
1. Click the _Personalize_ ( ![Personalize icon](../assets/do-not-localize/icon-personalize.svg) ) icon to use a personalization token.
1. In the personalization dialog, browse the schema tree on the left. Profile attributes (first name, last name, email, job title, and other profile fields) are listed.
1. Select an attribute. The editor inserts the corresponding Handlebars expression — for example, `{{profile.firstName}}`.
1. Add a fallback value to handle missing data: `{{profile.firstName | default: "there"}}`.
1. Click **[!UICONTROL Confirm]** or **[!UICONTROL Insert]**. The expression appears inline in the field.

+++Common personalization patterns {#personalization-patterns}

Use Handlebars expressions such as the following (personalization uses the same syntax described in [Personalize content](#personalize-content)):

* `{{profile.lastName}}` — Insert the recipient's last name.
* `{{profile.jobTitle}}` — Reference the recipient's job title in body copy.
* `{{profile.firstName}}, ready to take the next step?` — Combine token and static text inline.

For a first-name greeting with a fallback when the value is missing, use the `default` helper as shown in the earlier personalization steps (for example, first name with default `"there"`).

+++

+++Handlebars helpers {#handlebars-helpers}

Beyond `default`, the personalization editor includes built-in Handlebars helpers for conditional logic, text transformation, and date formatting. Use the editor's function browser to explore available helpers and insert them with the correct syntax.

>[!TIP]
>
>In the email design space, type `{{` directly in any text field to trigger an inline autocomplete dropdown listing available profile attributes — no need to open the full personalization dialog for quick insertions.

+++

+++AI-assisted expressions {#ai-personalization}

The [!DNL Coworker] in the personalization editor can generate Handlebars expressions from a plain-language description, explain what an existing expression does, and identify potential issues. Use it to accelerate expression authoring, especially for conditional logic or date-formatting helpers.

+++

For details about expression editor tools and syntax, see [Personalization expressions](./personalization-expressions.md).

### Edit linked URL tracking {#preview-and-edit-linked-urls}

{{$include /help/_includes/content-design-links.md}}

## Check and test the email {#check-and-test-the-email}

Use the desktop and mobile preview controls in the email design space toolbar to review your email layout before saving. Switch to dark mode preview to validate readability and contrast (see [Dark mode for email content](./email-dark-mode.md)).

Test profiles, [!UICONTROL Simulate content], and send proof workflows are not available in this Beta release. See [Current limitations](../marketing/email-channel.md#limitations) in the email channel overview.

Review [Validating email content](#validation) for content alerts you must resolve before journey activation.

## Validating email content {#validation}

Before your journey can be activated, the email content must be valid. [!DNL Marketo Optimizer] surfaces content-level alerts on the email and on the journey canvas. This section covers the alerts you may see and how to resolve them.

### Common content alerts {#content-alerts}

| Alert | What it means | How to resolve |
| ----- | ------------- | -------------- |
| **Subject line is missing** | The Subject line field is empty. | Open the email and enter a subject line on the **[!UICONTROL Content]** tab. Personalization tokens are allowed but the field cannot be empty. |
| **Email body is empty** | The canvas in the email design space has no content. | Click **[!UICONTROL Edit email body]** to open the email design space. Drag at least one Structure and one Content component onto the canvas, then click Save. |
| **Channel configuration not selected** | No email channel configuration has been chosen for the email node. | On the **[!UICONTROL Actions]** tab, select an Active **[!UICONTROL Email channel configuration]**. |
| **Channel configuration deleted** | The previously selected channel configuration has been deleted or is no longer Active. | On the **[!UICONTROL Actions]** tab, select another Active **[!UICONTROL Email channel configuration]**. If none are available, an administrator must create or reactivate one in [Email channel configuration](../admin/email-channel-configuration.md). |
| **Email size exceeds 100 KB** | Total email size (HTML, inline CSS, encoded content) is larger than the 100 KB ISP best-practice cap. | Reduce the email size: replace large inline images with externally-hosted images from Marketo Design Studio, remove unused inline CSS, simplify nested structures. |
| **Unresolved personalization token** | A Handlebars token references a profile attribute with no fallback, and the attribute may be missing for some recipients. | Add a fallback using the Handlebars `default` helper as described in [Personalize content](#personalize-content). Alternatively, restrict the journey audience to profiles where the attribute is guaranteed. |
| **Image not loaded** | An image component references an asset that is no longer available. | Click the image, open the asset picker, and re-select the asset from the Assets library. |

---
title: Autofill fields with Copilot (preview)
description: Learn how to use Copilot to suggest field values or autofill fields from copied text on card and document pages in Business Central.
author: jswymer
ms.author: jswymer
ms.reviewer: jswymer
ms.topic: how-to
ms.date: 12/01/2026
ai-usage: ai-assisted
ms.update-cycle: 180-days
ms.service: dynamics-365-business-central
ms.collection: bap-ai-copilot
ms.custom: bap-template
---

# Autofill fields with Copilot (preview)

[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/preview-banner.md)]

Copilot's autofill feature helps you by automatically filling in editable blank fields on your page. Use autofill when creating or modifying a record to get suggestions for field values that you can choose to keep or discard. Use **Auto paste** to get suggestions based on text that you copied to your clipboard.

When Copilot generates suggestions, it only accesses the business data you can access. Copilot never saves suggestions automatically but presents them for you to decide what to keep. Copilot uses AI, and suggestions might not be correct.

[!INCLUDE [preview-note](~/../shared-content/shared/preview-includes/production-ready-preview-dynamics365.md)]

<!-- [!INCLUDE [preview-note](~/../shared-content/shared/preview-includes/preview-note-d365.md)]-->

## Ways to autofill fields

Copilot can suggest field values in two ways:

- [Copilot icon in a field](#use-the-copilot-icon-in-a-field-to-get-suggestions): Get suggestions based on information on the page, your Business Central data, AI, or web search.
- [Auto paste](#use-auto-paste-to-fill-fields-from-copied-text): Fill fields using information copied from an email, document, or another application.

## Prerequisites

- Autofill must be activated, and you must have the required permissions to use it. Learn more in [Configure Copilot and agent capabilities](enable-ai.md).
- To enhance suggestions with results from the web, turn on **Enable Bing Search** in the **Copilot and agent capabilities** page. Learn more in [Searching the web with Copilot](ai-search-web-copilot.md).
- To use **Auto paste**, allow Business Central to read the clipboard in your browser. Most browsers prompt you to allow access the first time you use **Auto paste**, as described in [Use Auto paste to fill fields from copied text](#use-auto-paste-to-fill-fields-from-copied-text). If no prompt appears, refer to your browser's documentation for instructions on allowing clipboard access in the browser's site settings.

## Supported languages

[!INCLUDE[copilot-language-support-en-only](includes/copilot-language-support-en-only.md)]

<a name="availability"></a>

## Supported pages and fields

You can use autofill on editable fields in FastTabs on card and document pages, such as the **Customer Card** and **Sales Order** pages. This support includes fields that add-on apps (extensions) add to FastTabs.

Unsupported pages and dialogs:

- List pages, such as **Customers** and **Sales Orders**.
- Worksheet pages, such as **Put-away Worksheet**.
- Setup pages, such as **Company Information** and **General Ledger Setup**.
- Assisted setup pages, such as **Set up sales tax** and **Set up outgoing email**.
- Task dialogs.

Unsupported fields and controls:

- Noneditable fields.
- Fields in the FactBox pane.
- Fields listed in rows, such as lines on document pages.
- Multiline text fields.
- Masked fields, such as password and secret fields.
- Fields that uniquely identify a record, such as IDs and numbers assigned from a number series.
- Toggle switches.

Fields with conditional support:

- **Date, time, and currency code fields**: Autofill supports these fields only when you use **Auto paste**.
- **Fields that use web information**: Some suggestions depend on your Business Central environment settings. For example, Copilot can use information from the web to suggest address values only when your admin turns on **Enable Bing Search** on the **Copilot and agent capabilities** page.

<a name="use-autofill-on-fields"></a>
<a name="get-suggestions-from-a-field"></a>

## Use the Copilot icon in a field to get suggestions

Use the Copilot icon in a field to get suggested values based on the record's context. You don't need to copy text to your clipboard.

Open the page for editing, select a field, and then select the :::image type="icon" source="media/copilot-star-unfilled.png"::: **Suggest a value for this field and related fields** icon or press <kbd>Alt</kbd>+<kbd>I</kbd>. If the icon doesn't appear, this way of requesting suggestions isn't available for the field, so try another field. Date and time fields and currency code fields can receive suggestions from **Auto paste**, but don't offer this icon or shortcut.

:::image type="content" source="media/autofill-field.svg" alt-text="Shows a card page with a Copilot icon for generating suggestions for field values.":::

When you request suggestions from a field, Copilot generates suggestions only for fields in the FastTab that you're on. When Copilot finds suggestions, it automatically enters them in the fields in italics along with the :::image type="icon" source="media/autofill-info.png"::: **Show details** icon. Fields remain unchanged if Copilot doesn't find suggestions or if the fields don't support the autofill feature.

:::image type="content" source="media/autofill-suggested-value-field.svg" alt-text="Shows a suggested field with the accept and discard buttons.":::

<a name="autopaste"></a>

## Use Auto paste to fill fields from copied text

Use **Auto paste** to suggest field values from text that you copied from another application. For example, copy text about a customer from an email, then use **Auto paste** on the **Customer card** to suggest values for supported fields.

Unlike pasting into a single field, **Auto paste** uses Copilot to match the copied information to fields on the page. Your cursor position doesn't determine which fields receive suggestions, so you don't need to select a field first.

1. Copy the text that you want to use.
1. Open a supported card or document page to create or edit a record.
1. In the page header, select :::image type="icon" source="media/autofill-clipboard-ready-icon.png"::: **Auto paste ready** to open the **Clipboard** pane.

   If the :::image type="icon" source="media/autofill-clipboard-access-required-icon.png"::: **Clipboard access required** icon is shown instead, select it and allow clipboard access in your browser. Then select **Auto paste ready** to open the **Clipboard** pane.

   :::image type="content" source="media/auto-paste-clip.svg" alt-text="Screenshot of the Clipboard pane with copied text, the Show content toggle, and the Auto paste button.":::

1. Review the copied text in the **Clipboard** pane, then select **Auto paste**.
1. Review the suggested field values. Expand collapsed FastTabs or select **Show more** to see additional suggestions.
1. Accept, discard, or change the suggestions as needed. Learn more in [Review and manage suggestions](#review-and-manage-suggestions).

> [!TIP]
> If the page header is too narrow to show the clipboard button, open the page header's context menu and select **Auto paste**.

### Control clipboard access and visibility

The **Clipboard** pane has a **Show content** toggle that shows or hides the copied text. Business Central remembers your choice for the next time you open the pane. Hiding the text doesn't prevent **Auto paste** from using it.

If you previously blocked clipboard access, change the clipboard permission for Business Central in your browser's site settings. The clipboard button continues to show **Clipboard access required** until access is allowed. The permission prompt and available settings depend on your browser.

<a name="review-suggestions"></a>

## Review and manage suggestions

Whether you use the Copilot icon in a field or **Auto paste**, review the suggested values before accepting them. Copilot doesn't save suggested values automatically. You decide which suggestions to keep or discard.

When you hover over or select a field with a suggestion, the **Accept the suggestion** and **Discard the suggestion** buttons appear.

Use the following actions to review and manage suggestions:

| Task | Action | Keyboard shortcut |
|---|---|---|
| View details about a suggestion | Select the :::image type="icon" source="media/autofill-info.png"::: **Show details** icon next to the field. | <kbd>Alt</kbd>+<kbd>Up arrow</kbd> |
| Accept a suggestion | Select :::image type="icon" source="media/autofill-accept.png"::: **Accept the suggestion**. | <kbd>Enter</kbd> |
| Discard a suggestion and keep the original value | Select :::image type="icon" source="media/autofill-discard.png"::: **Discard the suggestion**. | <kbd>Delete</kbd> |
| Change a suggestion | Select **Change** in the suggestion details. | <kbd>F2</kbd> |
| Accept all suggestions | Select **Keep all** in the upper-right corner of the page. |- |
| Accept specific suggestions | Select the down arrow next to **Keep all**, clear the checkboxes for suggestions you want to discard, and then select **Keep selected**. |- |
| Discard all suggestions | Select the down arrow next to **Keep all**, then select **Discard all**. |-|

When you select **Show details**, you can see where the suggested value came from, such as the most frequently or recently used value, or **Clipboard**. For suggestions based on web searches, the details include a link to the source website, which opens in a new browser tab. You can also use the thumbs-up and thumbs-down icons in the suggestion details to provide feedback.

If you leave the page with unaccepted suggestions, Copilot prompts you to accept or discard them first.

<!--The first time you use Copilot, you're asked to accept the terms to continue.-->

## How Copilot provides suggestions

[!INCLUDE[autofill-suggestions-source](includes/autofill-suggestions-source.md)]

### About web search

> [!IMPORTANT]
> Copilot can autofill with suggestions from the web from update 26.4 onwards, initially in Sandbox environments only.

When Copilot searches the web on your behalf, it looks for publicly available information that could be used to fill out certain fields, saving you time and the need for app-switching. This process is similar to what you do manually: open a new browser tab, navigate to your favorite search engine, search for key terms, browse the top resulting websites, and finally copy the relevant information into Business Central. Copilot performs these steps automatically, but only for fields that might typically contain public domain information, and always indicates the source website where it found that information. 

For example, when you enter information in Business Central about a vendor, Copilot might suggest the full address, phone number, website, and registration number for that vendor.

> [!TIP]
> To try out or demonstrate Copilot's ability to search the web in an evaluation company, create a new vendor or customer record named "Adventure Works". Set the record's **Country/Region Code** field to **US**. Asking Copilot to autofill the address and contact details should result in Copilot suggesting field values from [www.adventure-works.com](https://www.adventure-works.com), a Microsoft-owned website with demonstration data for a fictitious company.

## Autofill behavior with other data-entry features

Business Central offers many other features that reduce data entry, such as customer templates and business process settings that default values. On some pages, for example, when you specify the value for a field, Business Central validates and automatically sets related fields, like zip code, and country/region. Unlike Copilot, these features don't use AI, and values are saved immediately.

If both Copilot and another feature set a value for the same field, the other feature's value overrides and discards Copilot's suggestion.

## Troubleshoot autofill with Copilot

- **The Copilot icon doesn't appear**: Ensure the page is open for editing and that autofill is activated with the required permissions. Check [Prerequisites](#prerequisites) and [Supported pages and fields](#supported-pages-and-fields). Date and time fields and currency code fields support **Auto paste**, but don't offer the field-level Copilot icon.
- **Copilot is already working**: You can't start another autofill request while Copilot is generating suggestions for the page. Wait for the request to finish, then review and accept or discard its suggestions before starting another request.
- **A field has no suggestion**: Copilot might not find a suitable value, or the field might not support autofill. Check the field restrictions in [Supported pages and fields](#supported-pages-and-fields). When you request suggestions from a field, only fields in that FastTab are considered.
- **There's nothing to paste with Auto paste**: **Auto paste ready** means that clipboard access is allowed, not that the clipboard contains usable text. If the clipboard is empty or contains only unsupported content, such as an image, the pane shows "There's nothing on the clipboard that can be pasted here." Copy text and reopen the pane.

## Related information

[Responsible AI FAQ for autofill (preview)](faqs-autofill.md)  
[Configure Copilot and agent capabilities](enable-ai.md)  
[Troubleshoot Copilot and agent capabilities](ai-copilot-troubleshooting.md)  
[Searching the web with Copilot](ai-search-web-copilot.md)  
[Keyboard shortcuts](keyboard-shortcuts.md)

[!INCLUDE[footer-include](includes/footer-banner.md)]

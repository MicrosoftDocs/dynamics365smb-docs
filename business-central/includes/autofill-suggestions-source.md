---
author: jswymer
ms.topic: include
ms.date: 12/01/2026
ai-usage: ai-assisted
ms.author: jswymer
ms.service: dynamics-365-business-central
ms.reviewer: jswymer
---
When you request suggestions from a field, Copilot uses information about the page and its fields, along with values already entered on the page, as context. If the selected field already contains a value, Copilot can use that value as a starting point for suggestions.

Copilot uses the mechanisms in the following table to provide suggestions. Suggested values aren't always AI-generated. However, Copilot always uses AI to determine which mechanisms apply and whether a suggestion is sufficiently relevant to the record.

|Mechanism|Description|
|-|-|
|Most Frequently Used|The value most frequently assigned to records in your company. The suggested value isn't computed using AI and comes directly from your Business Central data.|
|Most Recently Used|For fields that reference another table, the value is the most recently used reference or the most recently viewed record for that table. The suggested value isn't computed using AI and comes directly from your Business Central data.|
|Lookup selection|For fields that reference another table and have a short list of possible choices, AI is used to intelligently select from the possible values.|
|AI-generated|AI is used to intelligently generate the suggested value based on general knowledge available to AI.|
|Web Search|For fields that typically contain publicly available information, Copilot searches the web for potential matches and provides suggestions. AI is used to extract and match the best suggested value.|
|Clipboard|When you select **Auto paste**, Copilot uses text from your clipboard to suggest field values. AI is used to match the copied information to fields on the page.|

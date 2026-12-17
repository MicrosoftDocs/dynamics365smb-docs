---
title: Save and personalize List Views
description: Learn how to save and personalize list views in Business Central, bookmark views on your Role Center, and use updated filters from a bookmark.
author: brentholtorf
ms.topic: how-to
ms.devlang: al
ms.search.form:
ms.date: 12/16/2026
ms.author: bholtorf
ms.service: dynamics-365-business-central
ms.reviewer: bholtorf
ai-usage: ai-assisted
---
# Save and personalize list views

When you set a filter on a list and you want to keep the filter for later, you can save it as a view. To learn more about filtering lists, go to [Set filters on lists](ui-enter-criteria-filters.md#set-filters-on-lists).

If views exist, the **Views** group appears at the top of the filter pane. Views are variations of the list that is preconfigured with filters. You can define and save as many views as you want per list. The views will be available the next time you open the list, from any device or browser.

[!INCLUDE [about-ui-learn](includes/about-ui-learn.md)]

## To save a view

1. Open any list page.
2. Select ![Filter pane icon.](media/open-filter-pane-icon.png "Filter pane icon") at the top of the list or select <kbd>Shift</kbd>+<kbd>F3</kbd>.
3. Set one or more new filters. To learn more, go to [Set filters on lists](ui-enter-criteria-filters.md#set-filters-on-lists).
4. When you set  the filters, choose the ![Save View.](media/save_view_icon.png "Save View") icon.

    If you set a filter for a list view that was already saved as a view, the existing view updates when you save.
5. If you're saving a new view, enter a name for the view in the **All (Copy)** box, such as "Items I own".
6. To accept the name, select the <kbd>Enter</kbd> key or move the cursor from the text box.

If you don't give it a name, the default name is **All (Copy)**.

> [!TIP]
> Not seeing the ![Save View](media/save_view_icon.png "Save View") icon? To learn more, go to [Why don't I have a Save icon](/dynamics365/business-central/ui-views-faq#save).

## Bookmark a view on your Role Center

Starting in Business Central 2026 release wave 2, you can bookmark a saved list view to open it directly from your Role Center.

1. Open the list page, and then open the filter pane.
2. Under **Views**, select the saved view that you want to bookmark.
3. Select the ![Show more options.](media/show-more-options-icon.png "Show more options") icon for the view, and then select **Bookmark view**.

> [!NOTE]
> You can't bookmark the default list view. The **Bookmark view** action also isn't available when personalization isn't enabled.

An action named after the page and view is added to the navigation menu on your Role Center. For example, a bookmark for the **Items I own** view on the **Items** page is named **Items/Items I own**. Select the action to open the page with the saved view applied.

The bookmark refers to the saved view. If you change and save the view's filters, the bookmark opens the updated view.

To remove the bookmark, select the ![Show more options.](media/show-more-options-icon.png "Show more options") icon for the view, and then select **Bookmark view** again. Learn more about bookmarks in [Bookmark a page or report on your role center](ui-bookmarks.md).

## To rename or remove a view

1. For the view that currently displays the list, choose the ![Show more options.](media/show-more-options-icon.png "Show more options") icon to see which options are available.
2. Choose either the **Rename** or the **Remove** action.

## Managing Many Views

As the number of views on a page grows, you might need more control over how views are presented in the filter pane. With the **Personalizing** banner, you can hide unwanted views or reorder your views to get the perfect sequence. To learn more, go to [Personalize Your Workspace](ui-personalization-user.md).

## Related information

[List Views FAQ](ui-views-faq.yml)  
[Analyze list data using data analysis mode](analysis-mode.md)  
[Personalize Your Workspace](ui-personalization-user.md)  
[Work with [!INCLUDE[prod_short](includes/prod_short.md)]](ui-work-product.md)  
[Change Basic Settings](ui-change-basic-settings.md)  
[Change Which Features are Displayed](ui-experiences.md)  

[!INCLUDE[footer-include](includes/footer-banner.md)]

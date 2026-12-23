# Frequently asked questions

## Plant data

**I have not created the plant metafields. Does the theme still work?**
Yes. Without the `plant.*` metafields, Perennial works as a regular store, and everything that depends on plant data is left out:

- product cards have no season strip and no botanical name; they keep the same height, so rows stay aligned;
- the product page has no season calendar, growing sheet or shipping window, and the button never says Pre-order;
- the **Planting planner** has no rows and is hidden on your store;
- the **Variety comparison** shows a dash for each missing value;
- the **A to Z index** sorts products by title;
- **Calendar content** set to **Light and watering** shows nothing on cards.

You can add the metafields at any time. See [Plant data](metafields.md).

**The season calendar does not show.**
Check that the product has at least one month in a `plant.*_months` metafield, and that the namespace and key match [the table](metafields.md) exactly. For product cards, check **Show the season calendar** in **Theme settings > Product cards**.

**The button says Pre-order.**
The current month is not in the product's shipping months. Add it, or leave **Shipping months** empty.

## Products and content

**A product has no image.**
Its card and its product page show a botanical drawing in the image frame, in the colors of your theme. The card keeps the same size as the others. Add at least one image before you publish the product: shoppers buy plants they can see.

**A product name or price is very long.**
- On product cards, the product name always shows in full, over as many lines as it needs. Only the botanical name is cut after two lines, with an ellipsis; it shows in full on the product page.
- On the product page, the name wraps over as many lines as needed. Very long words, such as some botanical names, are hyphenated or broken rather than running off the screen.
- Prices wrap too: a sale price and its original price move to a second line when they do not fit.

Keep names short enough to read at a glance: put the variety in the name, and the details in the description.

**There are no jobs for this month.**
- **Season banner** with the **This month's jobs** layout: the jobs list is not shown. The photo and your text stay, balanced on their own. Avoid mentioning jobs in the banner text for months without any.
- **This month's jobs** section: it is hidden on your store for that month.
- Add **Job** blocks with the month, or with **Every month**, to fill them. Checked jobs are kept on the shopper's device until the end of the month.

**A month has no collection.**
In **Theme settings > Collections of the month**, a month without a collection shows no products in the menus. A **Season banner** whose **Collection** setting is empty shows no products for that month, and its button, in the layouts that have one, links to all products unless you set a **Button link**. It uses its own **Image**, or a botanical drawing if it has none. See [Collections of the month](settings.md#collections-of-the-month).

**A section I added does not appear on my store.**
Many sections stay hidden on your store until they have content: a collection, a product or blocks. In the theme editor they show a short note instead. [Sections](sections.md) says what each section needs.

## Search and filters

**How do I add filters such as light or pet safety?**
Add them in the Shopify Search & Discovery app, using your `plant` metafields. Without the app, shoppers can still filter by availability and price. See [Search](search.md#filters).

**Why is there no search field in my header?**
Only the **Centered logo** layout shows a search field, on computers. The other layouts, and all layouts on phones, show a magnifier icon that opens the search window. See [Search](search.md).

## Store setup

**How do I sell gift cards to someone else?**
On a gift card product, shoppers can open **Send this gift card to someone** and enter the recipient's email, name, message and sending date.

**How do I show unit prices, pickup availability or color swatches?**
Set them up in your Shopify admin. Perennial displays them automatically.

**Which languages are included?**
Your store's text is translated into English, French and German. The theme editor is in English and French. You can edit any wording in **Edit default theme content**.

**I want to change the code.**
Duplicate the theme first. Code changes are not covered by theme support and are lost if you install a new version; consider hiring a Shopify Partner.

## Support
Support covers bugs in the theme and questions about its features. Customization, app integration and update migration are not included.

Contact us through the [Perennial support form](https://form.jotform.com/263366583670062). Include your store URL and, if you can, a screenshot. We reply within 2 business days.

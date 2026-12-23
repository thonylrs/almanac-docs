# Search

Perennial offers search suggestions while shoppers type, a search page with filters and sorting, and the same filters on collection pages. Suggestions use Shopify's built-in predictive search: no app is needed. Filters are set up in the free Shopify Search & Discovery app.

## Where shoppers search

The search field depends on the [header layout](settings.md#header-layout):

| Header layout | On a computer | On a phone |
| --- | --- | --- |
| Centered logo | A search field on the left of the header, with suggestions below it | The magnifier icon opens the search window |
| Single row | The magnifier icon opens the search window | The magnifier icon opens the search window |
| Season tabs | The magnifier icon opens the search window | The magnifier icon opens the search window |

The **search window** is a band at the top of the screen, with the rest of the page dimmed. The cursor is placed in its field. Shoppers close it with the close button, the Escape key, or by tapping the dimmed page; the window keeps what they typed until they leave the page.

The search page (`/search`) also has its own field with suggestions.

## Suggestions

After two characters, suggestions appear in groups: **Plants and products** (with their price), **Collections**, and **Articles and pages**. The last line, **Search for "…"**, opens the full results page.

- Shoppers move through the suggestions with the arrow keys and open one with Enter. Pressing Enter without choosing a suggestion opens the full results.
- Escape closes the suggestions. In the header field and on the search page, a second Escape clears the field. In the search window, a second Escape closes the window.
- Screen reader users hear how many suggestions were found.
- Spelling correction and automatic capitals are turned off in the field, so phones do not change plant names as they are typed.

Suggestions come from your products, collections, pages and blog articles. To change what is found, or to add synonyms (for example "spring onion" and "scallion"), use the Search & Discovery app.

## Results and filters

The search page shows the number of results, the matching products as [product cards](settings.md#card-style), then the matching articles and pages. When nothing matches, it offers a link to all products. Collection pages show the same filters and sorting.

- Shoppers sort with the options Shopify provides for the page, such as relevance, best selling or price.
- Results update as soon as a filter is checked, without reloading the page. The address of the page changes too, so the browser's back button returns to the previous filters and a filtered page can be shared.
- If the browser cannot run the theme's scripts, an **Apply** button sends the filters instead.

### In season now
On collection pages, a button above the products reads **In season now: December** (the current month) with the number of matching products. It applies your month filter in one tap. It appears when:

- a list filter set up in the Search & Discovery app has a name containing "month" or "season", for example a `plant.season` metafield or tags;
- one of its values is the current month: its number (`12`), its name (`December`, or the name in your store language) or its short name (`Dec`);
- at least one product in the collection has that value.

Otherwise the button is not shown.

### Filters

Filters are set up in the **Shopify Search & Discovery** app, in **Filters**. Add the ones that suit your catalog, for example:

- product type, vendor or tags;
- your plant metafields, such as **Light** (`plant.exposure`) or **Safe for pets** (`plant.pet_safe`): see [plant metafields](metafields.md).

**Without the app**, Shopify still offers two filters on collection and search pages: **Availability** and **Price**. If you turn every filter off in the app, collection pages keep the sorting menu, and the search page shows its results across the full width, without filters or sorting.

The app also sets up **complementary products** for the [Product recommendations](sections.md#product-recommendations) section. Without the app, use the **Related** recommendation type.

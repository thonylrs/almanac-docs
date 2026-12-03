# Sections

Add, remove and reorder sections in the theme editor.

## Sections you can add

### In season now
A large image with a heading and a list of seasonal items. Settings: **Image**, **Heading**, **Button label**, **Button link**.
Each **Seasonal item** block has **Title**, **Text**, **Link** and **Months**. Enter month numbers separated by commas, for example `11,12,1`. The item shows only during those months. Leave **Months** empty to always show it. Up to 12 blocks.

### Featured collection
Products from one collection. Settings: **Heading**, **Collection**, **Products to show** (2 to 12), **Columns on desktop** (2 to 5).

### Planting planner
A month-by-month list of what to sow, plant and receive, starting with the current month. Settings: **Heading**, **Collection**, **Months open by default**. The planner reads the first 48 products of the collection and needs [plant metafields](metafields.md).

### Featured product
One product with its buy form. Setting: **Product**. Blocks: **Title**, **Botanical name**, **Vendor**, **Price**, **Shipping window**, **Variant picker**, **Buy buttons** (with **Show dynamic checkout buttons**), **Description**, **Custom Liquid** and app blocks.

### Product recommendations
Available on product pages. Settings: **Heading**, **Recommendation type** (related or complementary), **Products to show**. Complementary products are set up in the Shopify Search & Discovery app.

### Custom section
A section with a **Background** image that accepts theme blocks.

### Custom Liquid
Paste your own **Liquid code** or an app snippet.

## Header
Settings: **Logo**, **Logo height**, **Header layout** (single row or centered logo), **Menu**. Menus can have three levels. The header includes search, the customer account button (when customer accounts are enabled) and the cart.

## Footer
Settings: **Show newsletter signup**, **Heading**, **Show Follow on Shop button**, **Text**, **Menu**, **Show payment icons**. Social links come from theme settings. Country and language selectors appear when your store sells in more than one market or language.

## Page sections

- **Product**: media gallery and the same blocks as Featured product. The season calendar and plant facts appear below.
- **Collection**: **Products per page**. Filters are managed in the Shopify Search & Discovery app.
- **Search**: suggestions while typing, then results with filters and sorting.
- **Cart** and **Cart drawer**: **Show gift option**. The cart page also has **Show dynamic checkout buttons** and **Show order note**.
- **Contact form**: used by the `page.contact` template. Create a page and assign it the **contact** template.
- **Blog**, **Article**, **Page**, **Collections list**, **404** and **Password** need no settings.

## Subscriptions
When a product has selling plans (set up with a subscriptions app), the product page offers a one-time purchase or a subscription, and the cart shows the selected plan.

## Gift option
When a shopper checks **This is a gift**, the cart saves two attributes, **Gift** and **Gift message** (250 characters at most). They appear in the order details in your admin. The attribute names follow the language the shopper used.

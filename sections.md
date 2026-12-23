# Sections

Add, remove and reorder sections in the theme editor. Each section has a **Color scheme** setting, except the **Season banner**, which has one for its month panel only; it is not repeated below.

Many sections need content before they show on your store. In the theme editor they stay visible with a short note, so you can select them and fill them in. On your store, a section without content is either hidden or shows a botanical drawing in place of the missing image. Each section below says which.

- [Header and footer](#header-and-footer)
- [Sections you can add](#sections-you-can-add)
- [Theme blocks](#theme-blocks)
- [Page sections](#page-sections)

## Header and footer

### Header
The logo, the main menu, search, the customer account button and the cart. The account button shows on phones as well as computers, next to the cart, when customer accounts are enabled in your admin.

- **Logo**: leave empty to use the logo from **Theme settings > Identity**. **Logo height**: 24 to 96 px.
- **Main menu**: menus can have three levels.
- **Menu button**: when the window is too narrow for the menu, a button opens the same links in a drawer. This happens up to 1180 px wide with the single row and season tabs layouts, and up to 768 px with the centered logo. The image card of a mega menu does not show in the drawer.
- The layout (single row, centered logo or season tabs) and the sticky behavior are set in [Theme settings > Header](settings.md#header).

Blocks:

- **Mega menu** (up to 8). Enter the exact title of a top-level menu item that has nested links, for example "Plants". With **Show three products of the month** on, its panel gets products from the collection of the current month (see [Collections of the month](settings.md#collections-of-the-month)). It can also show an image card with a heading and a link; without a link, the card uses the link of the menu item. The image card shows only when it has an image. The products of the month show only when the current month has a collection.

Search in the header is described in [Search](search.md).

### Footer
- **Show the "This month" row**: the month sentence and the shipping note from **Theme settings > Seasons and calendar**, so the footer echoes the top of the page.
- **Show social media icons** (links come from **Theme settings > Social media**), **Show Follow on Shop button**, **Show payment icons**.
- Country and language selectors appear when your store sells in more than one market or language.

Blocks (up to 4):

- **Brand** (one): **Show logo** and a **Text**. Without a logo, the store name is shown.
- **Footer menu**: a **Heading** and a **Footer menu**. Without a menu, only the heading shows on your store.
- **Newsletter** (one): a **Heading** and a **Text** above the signup form.

## Sections you can add

### A to Z index
Products of a collection listed alphabetically by botanical name, or by title when a product has none, with a letter bar to jump through the list. Settings: **Heading**, **Collection** (up to 50 products).
Without a collection, or with an empty one, the section is hidden on your store.

### Before and after
Two images of the same place, compared with a slider. Settings: **Heading**, **Text**, **Before image**, **Before label**, **After image**, **After label**. The labels default to "Before" and "After". Use two images with the same proportions and framing.
Until both images are set, your store shows a botanical drawing in their place.

### Custom Liquid
Paste your own **Liquid code** or an app snippet.

### Custom section
An empty section that accepts [theme blocks](#theme-blocks) and app blocks, with an optional **Background** image. In the editor, a section without a background shows a drawing; your store shows none.

### Customer reviews
Quotes from your customers. Setting: **Heading**.
**Review** blocks (up to 6): **Quote**, **Name**, **Detail** (for example a town or the product bought), **Rating** (0 to 5, 0 hides the stars) and **Product**. Only show ratings your customers really gave.
Without reviews, the section is hidden on your store.

### FAQ
Questions that open and close. Settings: **Heading**, **Text**, **Open the first question**, **Add FAQ structured data** (helps search engines show your answers; use it on one FAQ section per page).
**Question** blocks (up to 20): **Question** and **Answer**.
Without questions, the section is hidden on your store.

### Featured collection
Products from one collection. Settings: **Heading**, **Collection**, **Products to show** (2 to 12), **Columns on desktop** (2 to 5).
Until you choose a collection, the section shows sample cards, with sample months or a sample light and watering. When the chosen collection has no products, the section is hidden on your store.

### Featured product
One product with its buy form. Setting: **Product**. Blocks: **Title**, **Botanical name**, **Vendor**, **Price**, **Shipping window**, **Variant picker**, **Buy buttons**, **Description**, **Custom Liquid**, [theme blocks](#theme-blocks) and app blocks. See [Product](#product) for the product blocks.
Without a product, the section is hidden on your store.

### Image mosaic
Up to 5 images in a mosaic, the first one larger. Setting: **Heading**.
**Image** blocks: **Image**, **Caption** and **Link**.
Without blocks, your store shows three botanical drawings.

### Image with text
An image next to [theme blocks](#theme-blocks) and app blocks. Settings: **Image**, **Image position** (left or right). Without an image, a botanical drawing keeps the two columns.

### In season now
A large image with a heading and a list of seasonal items that changes with the months. Settings: **Image**, **Heading**, **Button label** (leave empty to hide the button), **Button link** (leave empty to link to all products).
**Seasonal item** blocks (up to 12): **Heading**, **Text**, **Link** and **Months**. Enter month numbers separated by commas, for example `11,12,1` for November to January. An item shows only during its months; leave **Months** empty to always show it.
In the editor, items out of season are kept but hidden. If no item is in season, a note says so in the editor; your store shows the image and heading only.

### Key figures
A few numbers about your business. Setting: **Heading**.
**Figure** blocks (up to 6): **Number**, **Label** and **Text**.
Without figures, the section is hidden on your store.

### Light and watering
Care cards with icons, to help shoppers pick a plant for their room. Settings: **Heading**, **Text**, **Columns on desktop** (2 to 5). Narrower windows show fewer columns, so the text of each card stays easy to read.
**Care card** blocks (up to 8): **Icon** (sun, part shade, shade, drop, watering can, frost, pets, pot), **Number of icons** (1 to 3, for example 3 drops for a thirsty plant), **Heading**, **Text**, **Link**.
Without cards, the section is hidden on your store.

### Logos and labels
Certifications, awards or press logos. Setting: **Heading**.
**Logo** blocks (up to 12): **Image**, **Name** (used as the image description, and shown when there is no image), **Caption**, **Link**.
Without blocks, your store shows four botanical drawings.

### Multicolumn
Columns of [theme blocks](#theme-blocks) and app blocks. Settings: **Heading**, **Columns on desktop** (2 to 4).

### Store info
Address, phone, opening hours and pickup details for your shop, nursery or garden center. Settings: **Heading**, **Address**, **Show a directions link**, **Phone**, **Pickup details**, **Image**.
**Opening hours** blocks (up to 8): **Days** and **Hours**.
Without an address, phone, pickup details or opening hours, the section is hidden on your store.

### Planting planner
A month-by-month table of what to sow, plant, enjoy in flower and receive, starting with the current month. Settings: **Heading**, **Text**, **Collection**, **Products shown** (4 to 24 rows). The first 50 products of the collection are read.
Each product with sowing, planting, flowering or shipping months gets a row. Products without [plant metafields](metafields.md), or with the same state all year, are skipped. When no product has a row, the section is hidden on your store.

### Product recommendations
Available on product pages only. Settings: **Heading**, **Recommendation type** (related or complementary), **Products to show** (2 to 8). Complementary products are set up in the Shopify Search & Discovery app. When Shopify has no recommendation for a product, the section shows nothing.

### Recently viewed
The products this shopper looked at last, stored in their browser. Settings: **Heading**, **Products to show** (2 to 8).
The section stays hidden until the shopper has viewed another product. In the editor, a note explains this.

### Rich text
A column of [theme blocks](#theme-blocks) and app blocks. Setting: **Alignment** (left or center).

### Season banner
The large banner at the top of the home page, which follows the current month. Setting: **Season banner layout**. **Theme setting** uses the default chosen in **Theme settings > Seasons and calendar**.

- **The year, current month open**: twelve months, with the current one open as a panel. Settings: **Month panel color scheme**, **Products from the collection** (0 to 4 products in the panel, 0 hides them).
  - The bar in each month follows the number of products in its [collection of the month](settings.md#collections-of-the-month): the more products, the taller the bar. On phones, a strip of twelve cells replaces the months, and the color of a cell gets stronger with more products. A month without products keeps the lowest bar and the lightest cell.
  - Pick these collections in **Theme settings > Collections of the month**. Until at least one month has a collection, all twelve months look the same, in a neutral color, and are not links. The panel still shows the current month with your heading, text and button. It has no products, its button links to all products unless you set a **Button link**, and without an **Image** it shows a botanical drawing. To fill the panel on its own, pick a **Collection** in the section.
- **Specimen sheet**: one product presented like a herbarium sheet. Settings: **Product** (leave empty for the first product of the collection that has a botanical name, or its first product if none of the first 12 has one), **Second button label** and **Second button link** (the second button shows only when it has both).
- **This month's jobs**: a photo with a note and the garden jobs of the month. Settings: **Note on the photo: heading** and **Note on the photo: text**. Add **Job** blocks, each with a **Month**, **Heading**, **Text**, **Product** and **Link label**.

Shared settings: **Image** (leave empty for the image of the collection, or of the product for the Specimen sheet), **Heading**, **Text**, **Collection** (leave empty for the collection of the current month), **Button label** and **Button link** (leave empty to link to the collection, or to all products when there is none; the jobs layout has no button).
With the jobs layout, the list of jobs appears only when Job blocks are set for the current month. Without one, the photo and the text are balanced on their own. Mention the jobs in your text only if you add them.

### Season tiles
One tile per season. Settings: **Heading**, **Hemisphere** (northern or southern), which sets the tile marked as the current season.
**Season** blocks (up to 4): **Season**, **Heading** (leave empty for the season name), **Text**, **Collection** (without one, the tile is not a link) and **Image**.
Without tiles, the section is hidden on your store.

### Slideshow
Full-width slides with a heading and a button. Settings: **Slideshow name** (read by screen readers), **Text position**, **Change slides automatically**, **Change slides every** (4 to 10 seconds). Automatic slides stop when a shopper hovers or focuses the slideshow, can be paused, and do not move for shoppers who prefer reduced motion.
**Slide** blocks (up to 6): **Image** (leave empty for a botanical drawing), **Heading**, **Text**, **Button label**, **Button link**. The button shows only when it has both a label and a link.
Without slides, your store shows one botanical drawing.

### This month's jobs
A checklist of garden jobs for the current month. Shoppers can check off jobs; their list is kept on their device until the end of the month. Settings: **Heading**, **Text**.
**Job** blocks (up to 48): **Month** (or every month), **Heading**, **Text**, **Product**, **Link label** (leave empty for the product name).
When no job is set for the current month, the section is hidden on your store.

### Variety comparison
A table comparing 2 to 4 products, built from the [plant metafields](metafields.md). Setting: **Heading**. **Product** blocks (up to 4). A value missing for a product shows a dash.
With fewer than two products, the section is hidden on your store.

### Video
A video uploaded to Shopify, or a YouTube or Vimeo link. Settings: **Heading**, **Text**, **Video** (takes priority over the link), **YouTube or Vimeo link**, **Cover image**, **Video description** (read by screen readers; leave empty to use the heading).
When you add the section, the link holds a sample YouTube video from Shopify: replace it with your own. The video loads only when the shopper presses play. Until then, the page shows the cover image (or a botanical drawing) with a play button, and nothing is loaded from YouTube or Vimeo.
Without a video or a link, your store shows a botanical drawing.

## Theme blocks

These blocks can be added to **Custom section**, **Image with text**, **Multicolumn**, **Rich text**, **Product** and **Featured product**, and inside a **Group**. **Price**, **Season strip** and **Growing sheet** show the product of the section or page unless you pick another.

- **Button**: **Button label**, **Link**, **Style** (primary, secondary or text link), **Open in a new window**. Without a link, the button shows only in the editor.
- **Custom Liquid**: your own **Liquid code** or an app snippet. To add code on its own, outside these sections, use the [Custom Liquid](#custom-liquid) section.
- **Group**: holds other blocks. Listed as **Column** and **Row** when you add a block. **Layout direction**, **Alignment**, **Space between blocks**, **Padding**, **Show as a panel** with its own **Color scheme**.
- **Growing sheet**: light, hardiness, watering, mature size, pets and days to harvest, from the plant metafields. **Product** (leave empty for the product of the section or page) and **Heading**. Shows nothing on your store when the product has none of these fields.
- **Heading**: **Heading**, **Heading level** (h2 to start a new part of the page, h3 inside one), **Size**, **Alignment**.
- **Icon with text**: **Icon**, **Heading**, **Text**.
- **Image**: **Image**, **Image ratio**, **Link**. Without an image, it shows nothing on your store.
- **Price**: the price of a **Product** (leave empty for the product of the section or page).
- **Season strip**: the twelve-month calendar of a **Product**, with **Show month initials and legend**. Shows nothing on your store when the product has no season months.
- **Spacer**: **Height** (8 to 160 px).
- **Text**: **Text**, **Text style** (large, normal or small), **Alignment**.

## Page sections

These sections belong to a page template and cannot be added elsewhere.

### Product
The media gallery, the product blocks, then the season calendar and plant facts. Settings: **Gallery on desktop** (thumbnails on the side, or a grid of two columns) and **Growing section heading** (the heading above the season calendar and plant facts; leave empty for "Growing guide", translated into the language of your store). On mobile, media scroll sideways with dots. The gallery starts with the media of the selected variant, then shows the others in the order set in your admin.

Product blocks, also used by **Featured product**:

- **Title**, **Vendor**, **Description**, **Variant picker**, **Custom Liquid**.
- **Botanical name**: from `plant.botanical_name`. Shows nothing when it is empty.
- **Shipping window**: from `plant.ship_months`. Says whether the product ships now and gives a dispatch date. Settings: **Days to prepare an order** (0 to 10), **Dispatch on weekdays only**, **Dispatch day**. Shows nothing without shipping months.
- **Buy buttons**: quantity, add to cart and **Show dynamic checkout buttons**. Out of season, the button reads **Pre-order** (see [Shipping months](metafields.md#shipping-months-plantship_months)).
- [Theme blocks](#theme-blocks) and app blocks.

When a product has selling plans (set up with a subscriptions app), the product page offers a one-time purchase or a subscription, and the cart shows the selected plan.

### Collection
The collection banner, filters, sorting and product cards. Settings: **Collection image ratio** (the image is cropped around the focal point set in your admin) and **Products per page** (8 to 48). Filters and sorting are described in [Search](search.md#filters).

### Search
Search results with filters and sorting. See [Search](search.md).

### Cart and Cart drawer
Each line shows the product, the chosen options (for example "Pot size: 3 L"), the details the shopper entered on the product page (a link when they uploaded a file), the purchase plan for a subscription, any discount on the line, and the unit price when the product has one. A discount line starts with a tag icon, and screen readers announce it as "Discount:" followed by its name and amount. Prices follow the currency format set in your admin.

**Show gift option** on both. The cart page also has **Show dynamic checkout buttons** and **Show order note**.
When a shopper checks **This is a gift**, the cart saves two attributes, **Gift** and **Gift message** (250 characters at most). They appear in the order details in your admin, in the language the shopper used.

### Contact form
Used by the `page.contact` template. Create a page and assign it the **contact** template.

### Other pages
**Blog**, **Article**, **Page**, **Collections grid**, **Not found** (404) and **Password** have only the color scheme.

### Sections you will not see in the editor
**Predictive search** and **Quick add** have no settings. The theme loads them in the background to show search suggestions and the quick add window (see [Product cards](settings.md#other-card-settings)).

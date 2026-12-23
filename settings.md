# Theme settings

Open the theme editor and select **Theme settings** (the gear icon). The groups follow the order in which you usually set up a store.

- [Identity](#identity)
- [Colors](#colors)
- [Typography](#typography)
- [Layout](#layout)
- [Product cards](#product-cards)
- [Seasons and calendar](#seasons-and-calendar)
- [Header](#header)
- [Collections of the month](#collections-of-the-month)
- [Social media](#social-media)

The four presets (Perennial, Glasshouse, Furrow and Garland) set different values for many of these settings. Switching presets overwrites your color and font choices.

## Identity

- **Logo**: shown in the header and the footer. Without a logo, the store name is shown. The header section can use a different logo and sets its height.
- **Favicon**: the small icon in the browser tab. Use a square image of at least 32 x 32px.

## Colors

- **Color schemes**: background, text, buttons, borders and badges. Each section picks one scheme.
- **Cards and panels**: the scheme of Specimen and Seed packet cards, and of panels laid over images: slideshow, banner notes, captions, care cards and this month's jobs.
- **Sale badge**: the scheme of the badge on discounted products. On cards, the percentage and the crossed-out price are those of the cheapest variant; when only another variant is discounted, the badge says "Sale" without a percentage.
- **Seasonal background**: turn on **Change the background with the seasons** to replace the background of the first color scheme with the color of the current season. Set one color each for **Winter** (December to February), **Spring** (March to May), **Summer** (June to August) and **Autumn** (September to November). Each has its own text color (**Winter text** and so on): leave it empty to keep the text of the color scheme.

Keep a contrast of at least 4.5:1 between text and background so everyone can read your store. Check it again when you change a seasonal color.

## Typography

- **Heading font** and **Body font**.
- **Heading weight** (400 to 900). If the heading font has no file at this weight, the weight chosen in the font picker is used.
- **Heading letter spacing** (-30 to 0, in thousandths of an em). 0 keeps the font as designed; negative values tighten large headings.

## Layout

- **Corners and shadows**:
  - **Calendar**: slightly rounded corners.
  - **Herbarium**: square images, round buttons and a soft shadow under framed images.
  - **Notebook**: rounded corners, no shadow.
- **Page width**: 1200 to 1600 px.
- **Space between sections**: compact, normal or airy.

## Product cards

### Card style
Product cards appear in collections, search results, featured collections and recommendations. Pick one of three styles:

- **Calendar**: the photo, then a twelve-month season strip with the current month outlined, the name, the botanical name and the price. The strip shows the months set in the plant metafields, or light and watering (see **Calendar content** below).
- **Specimen**: a herbarium sheet in the **Cards and panels** color scheme. Badges sit on the photo. A label below gives the botanical name in large type, the common name, the price and a small round season dial.
- **Seed packet**: a seed packet in the **Cards and panels** color scheme, with a square photo. A colored flap names the product's category (see **Seed packet flaps** below). The packet lists the sowing months (or the planting months) and the time to harvest in weeks, from `plant.days_to_harvest`, when they exist. With the quick add button on, it shows as a text button at the bottom of the packet.

On all three styles, product names show in full and botanical names are cut after two lines. A card without plant data keeps the same height as the others, so cards in a row stay aligned.

![The same Japanese maple shown as a Calendar card, a Specimen card and a Seed packet card.](images/card-styles.jpg)

### Other card settings
- **Image shape**: portrait, square or natural. Seed packet cards are always square.
- **Text alignment**: left or center.
- **Show the quick add button**: lets shoppers add a product to the cart without opening its page. A product with one variant goes straight to the cart. For a product with several variants, a window opens with the variant choice, the add button and the variant's media: its image, video or 3D model, which changes when the shopper picks another variant. A video or 3D model loads only when the shopper presses play. Sold out products, gift cards and products sold only by subscription have no quick add button.

### Plant information
These details come from the [plant metafields](metafields.md) of each product. A field left empty is simply not shown.

- **Show the botanical name**.
- **Show the season calendar**.
- **Calendar content**: **Season months** suits outdoor plants. **Light and watering** suits plants that grow all year, such as houseplants: a line with the plant's light and watering, each with its icon, replaces the months. A card shows nothing there when the product has neither.

### Seed packet flaps
Up to four **Keyword** fields, each followed by its **Flap color** and an optional **Flap text color**. Leave the text color empty to use black or white, whichever is easier to read. The flap takes the color of the first keyword found in the product type or tags. Without a match, the flap uses the button color and shows the product type.

## Seasons and calendar

### Season calendar
The colors that mark months in the season calendar: **Sowing**, **Planting**, **Flowering**, **Shipping** and **Dormant**.

### Year marker
- **Year marker**: shows where we are in the year at the top of every page: a **twelve-month ruler and sentence**, the **sentence only**, or **none**.
- **Shipping note**: a short, factual line such as "Next dispatch on Tuesday". It is shown with the year marker, next to the season tabs and in the footer's "This month" row. Leave it empty to hide it.
- **One sentence per month**, from **January** to **December**. It is shown at the top of every page during that month, and in the footer if its "This month" row is on.

### Season banner
- **Default layout**: the layout used by Season banner sections set to **Theme setting**. See [Season banner](sections.md#season-banner) for the three layouts.

## Header

### Header layout
- **Single row**: the logo on the left, then the menu, search, account and cart icons, on one row. In windows up to 1180 px wide, the menu moves into a drawer opened by a button.
- **Centered logo**: the logo in the middle, the menu on a row below, or in a drawer in windows up to 768 px wide. On computers, a search field sits on the left of the header and shows suggestions as shoppers type. On phones, the field becomes a magnifier icon. See [Search](search.md).
- **Season tabs**: a row of four tabs above the header, **Winter**, **Spring**, **Summer** and **Autumn**, with the current season marked, and the shipping note next to them. The store name is larger and a thick rule closes the header. In windows up to 1180 px wide, the menu moves into a drawer opened by a button; between 1181 and 1439 px, the store name is slightly smaller, to leave room for the menu. With this layout, the shipping note moves next to the tabs instead of the year marker.

![The three header layouts on a computer: Single row, Centered logo and Season tabs.](images/header-layouts.jpg)

### Sticky header
- **Always**: the header stays at the top of the screen.
- **When scrolling up**: it hides as shoppers scroll down and comes back when they scroll up.
- **Never**: it scrolls away with the page.

### Season tabs
Used by the **Season tabs** layout. Pick a collection for **Winter**, **Spring**, **Summer** and **Autumn**. A tab without a collection links to the collections page.

## Collections of the month

Pick the collection that represents each month, from **January** to **December**. It feeds:

- the three products of the month in the mega menu and the menu drawer;
- the links of the twelve months in the **Season banner**, with the **The year, current month open** layout;
- the **Season banner** when its **Collection** setting is empty.

A month without a collection shows no products there.

## Social media

Links for **Instagram**, **Facebook**, **Pinterest**, **YouTube**, **TikTok** and **X**. They appear in the footer when **Show social media icons** is on. Empty fields are hidden.

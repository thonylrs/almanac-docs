# Plant data: the metafields to create

Perennial shows when to sow, plant, enjoy flowers and receive each product. It reads this information from product metafields in the `plant` namespace. You create each metafield once for the whole store, then fill it in on each product.

Every field is optional. A product with an empty field simply does not show that piece of information: nothing breaks and no empty box appears.

## Step 1: create the definitions

1. In your Shopify admin, go to **Settings > Metafields and metaobjects**.
2. Select **Products**, then **Add definition**.

3. Enter the **Name**, for example `Sowing months`.
4. In **Namespace and key**, enter the exact value from the table below, for example `plant.sow_months`. The theme only finds the field if the namespace and key match exactly, in lowercase.
5. Select the **Type**. For month fields, choose **Integer**, then **List of values**. For the botanical name, choose **Single line text** and keep **One value**.

6. Optional, for month fields: under **Validations**, set the minimum to 1 and the maximum to 12. Shopify will then refuse a mistyped month.
7. Select **Save**. Repeat for each field you need.

| Name | Namespace and key | Type |
| --- | --- | --- |
| Botanical name | `plant.botanical_name` | Single line text, one value |
| Light | `plant.exposure` | Single line text, list of values |
| Hardiness | `plant.hardiness` | Single line text, one value |
| Watering | `plant.watering` | Single line text, one value |
| Mature size | `plant.mature_size` | Single line text, one value |
| Safe for pets | `plant.pet_safe` | True or false |
| Sowing months | `plant.sow_months` | Integer, list of values |
| Planting months | `plant.plant_months` | Integer, list of values |
| Flowering months | `plant.bloom_months` | Integer, list of values |
| Shipping months | `plant.ship_months` | Integer, list of values |
| Days to harvest | `plant.days_to_harvest` | Integer, one value |

You don't need all of them. A houseplant shop can skip sowing and days to harvest; a seed shop can skip mature size and pet safety.

## Step 2: fill in a product

1. Open a product in **Products**.
2. Scroll down to **Metafields**. Each definition you created has a row.

3. Enter the values, then select **Save**.

To fill in many products at once, use **Bulk edit** from the product list and add the metafield columns.

## Months: the format

- A month is a number from 1 (January) to 12 (December).
- Add one value per month. A season from March to May is three values: `3`, `4`, `5`.
- A season that runs over the new year is entered as it comes: `11`, `12`, `1`, `2`. The order does not matter.
- On cards, twelve months give a line of text instead of the strip or dial: **In flower all year**, **Plant all year**, **Sow all year** or **Ships all year**.

## Field by field

### Botanical name: `plant.botanical_name`

- **Format**: the Latin name, as it should appear. Example: `Lavandula angustifolia 'Hidcote'`.
- **Where it shows**: under the product name on cards (if **Show the botanical name** is on in **Theme settings > Product cards**), on the product page (Botanical name block), large on the Specimen card and on the Specimen sheet banner.
- **If it is empty**: cards and the product page show only the product name. The Specimen sheet banner shows the product name large instead.

### Light: `plant.exposure`

- **Format**: one value per light condition, in words. Example: `Full sun`, `Partial shade`.
- **Icon**: the theme picks the icon from the first value. "Low" or "shade" gives a shade icon; "medium" or "partial" gives a half-shade icon; anything else, such as "sun" or "bright", gives a sun icon. French words work too (faible, mi-ombre, ombre).
- **Where it shows**: in the growing sheet of the product page; on cards when **Calendar content** is set to **Light and watering**; in the variety comparison section.
- **If it is empty**: the Light line is not shown.

### Hardiness: `plant.hardiness`

- **Format**: free text. Example: `−15 °C` or `USDA zone 6`.
- **Where it shows**: in the growing sheet of the product page and in the variety comparison.
- **If it is empty**: the line is not shown.

### Watering: `plant.watering`

- **Format**: free text, short. Example: `Low` or `Keep moist`.
- **Where it shows**: in the growing sheet; on cards when **Calendar content** is set to **Light and watering**; in the variety comparison.
- **If it is empty**: the line is not shown.

### Mature size: `plant.mature_size`

- **Format**: free text. Example: `50 cm × 60 cm`.
- **Where it shows**: in the growing sheet and in the variety comparison.
- **If it is empty**: the line is not shown.

### Safe for pets: `plant.pet_safe`

- **Format**: true or false.
- **Where it shows**: in the growing sheet, as **Safe for pets** (true) or **Toxic to pets** (false).
- **If it is empty**: nothing is said about pets. Leave it empty rather than false when you don't know: false tells shoppers the plant is toxic.

### Sowing months: `plant.sow_months`

- **Format**: months, see above. Example: `3`, `4`.
- **Where it shows**: in the season calendar of the product page, the season strip of cards, the planting planner and the Seed packet card (sowing period).
- **If it is empty**: no sowing row. The Seed packet card shows the planting months instead, if there are any.

### Planting months: `plant.plant_months`

- **Format**: months. Example: `3`, `4`, `5`, `9`, `10`.
- **Where it shows**: in the season calendar, the strip or dial of cards, the planting planner and the Specimen sheet banner.
- **If it is empty**: no planting row. The card dial uses the sowing months if there are any.

### Flowering months: `plant.bloom_months`

- **Format**: months. Example: `6`, `7`, `8`.
- **Where it shows**: in the season calendar, the strip or dial of cards, the planting planner and the Specimen sheet banner.
- **If it is empty**: no flowering row or arc.

### Shipping months: `plant.ship_months`

- **Format**: months when you send the product. Example: `3`, `4`, `5`, `9`, `10`, `11`.
- **Where it shows**:
  - Product page (Shipping window block): whether the product ships now, the expected dispatch date and the shipping months. The dispatch date uses the preparation days and dispatch day set in the block.
  - Out of season, the product page names the next shipping month, the add to cart button reads **Pre-order, ships from** that month, and the month is saved on the order line as **Ships in**. The quick add window does the same. The quick add button of product cards also saves the month on the order line; on seed packet cards it reads **Pre-order** when the badge already gives the month, or **Pre-order, ships from** that month when two other badges take its place.
  - Cart: each line says when it ships, and lines are grouped by shipping month.
- **If it is empty**: no shipping message, no pre-order: the product is sold as usual.

Pre-order here is a message and a line item property. Payment is still collected at checkout as usual. If you charge later or take deposits, use a pre-order app.

### Days to harvest: `plant.days_to_harvest`

- **Format**: a whole number of days from sowing to harvest. Example: `56`.
- **Where it shows**: on the Seed packet card, rounded to weeks (56 days shows as 8 weeks); in the growing sheet and the variety comparison, in days.
- **If it is empty**: the harvest line is not shown.

## Checking your work

Open the product page on your store. If a field you filled in does not show:

- check the namespace and key in **Settings > Metafields and metaobjects > Products**: `plant.sow_months`, not `custom.sow_months` or `plant.sowing_months`;
- check the type: months must be **Integer, list of values**, not single line text;
- check the theme setting: the season strip on cards needs **Show the season calendar** on in **Theme settings > Product cards**.

![Climbing rose product page with the growing sheet and the twelve-month season calendar.](images/product-calendar.jpg)

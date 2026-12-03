# Plant data

The season calendar, plant facts, shipping message and planting planner read product metafields in the `plant` namespace.

## Create the definitions

In your Shopify admin, go to **Settings > Metafields and metaobjects > Products** and select **Add definition**. Create one definition per row. The namespace and key must match exactly.

| Name | Namespace and key | Type | Example |
| --- | --- | --- | --- |
| Botanical name | `plant.botanical_name` | Single line text | Lavandula angustifolia 'Hidcote' |
| Light | `plant.exposure` | Single line text, list of values | Full sun, Partial shade |
| Hardiness | `plant.hardiness` | Single line text | −15 °C |
| Watering | `plant.watering` | Single line text | Low |
| Mature size | `plant.mature_size` | Single line text | 50 cm × 60 cm |
| Safe for pets | `plant.pet_safe` | True or false | False |
| Sowing months | `plant.sow_months` | Integer, list of values | 3, 4 |
| Planting months | `plant.plant_months` | Integer, list of values | 3, 4, 5, 9, 10 |
| Flowering months | `plant.bloom_months` | Integer, list of values | 6, 7, 8 |
| Shipping months | `plant.ship_months` | Integer, list of values | 3, 4, 5, 9, 10, 11 |

## Fill in your products

Open a product, scroll to **Metafields** and enter the values. Months are numbers from 1 (January) to 12 (December), one value per month. A season that runs over the new year is entered as 11, 12, 1, 2.

Every field is optional. A product with no value simply does not show that line.

## What shoppers see

- **Season calendar**: on product pages and, if enabled, on product cards. The current month is outlined.
- **Plant facts**: light, hardiness, watering, mature size and pet safety on product pages.
- **Shipping window**: if the current month is a shipping month, the product page says it ships within a few days. Otherwise it names the next shipping month, the add to cart button reads **Pre-order**, and the month is saved on the order line as **Ships in**.

Pre-order here is a message and a line item property. Payment is still collected at checkout as usual. If you charge later or take deposits, use a pre-order app.

### ShopItem
###### Attributes
- `raw` [dict] - Raw data from SnailAPI (can be used to reconstruct object).
- `name` [str] - Display Name of this shop item.
- `description` [str] - The displayed description of this shop item.
- `rarity` [str] - The displayed rarity of this shop item.
- `icon` [str] - URL of the main icon.
- `featured_icon` [str] - URL of the featured icon.
- `other_items` [list] - Any other items which are included in this shop item. (not bundle).
- `price` [str] - V-Buck price of this shop item.
- `offer_id` [str] - Offer ID for this shop item.
- `panel` [str] - The panel the shop item is displayed in.
- `is_giftable` [bool] - Whether or not this shop item is giftable.
- `is_refundable` [bool] - Whether or not this shop item is giftable.
- `price_without_discount` [int] - Shop item price without any sort of discounts.
- `items` [list] - Shop item items, None if the shop item is not a bundle.
- `details_icon` [str] - URL of the details icon, None if shop item is not a bundle.
___
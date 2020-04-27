# Cosmetics
___
```
await snail.cosmetics.get_all_cosmetics_ids() -> list:
```
Gets a list of every cosmetics ID.
###### Returns
List of all cosmetics IDs.
___
```
await snail.cosmetics.search_cosmetics(**search_parameters: dict) -> list:
```
Gets a list of every cosmetic that falls under a certain query.
###### Parameters
- `description` [str] (Optional) - Description of a cosmetic.
- `id` [str] (Optional) - ID of a cosmetic.
- `name` [str] (Optional) - Name of a cosmetic.
- `rarity` [str] (Optional) - Rarity of a cosmetic.
- `set` [str] (Optional) - Set of cosmetic.
- `type` [str] (Optional) - Type of a cosmetic.
###### Raises
- `InvalidParameters` - If none or more than 1 parameters are provided.
- `NotFound` - If no cosmetics are found matching parameters.
###### Returns
List of [BRCosmetic](https://github.com/xMistt/snailapi/wiki/BRCosmetic) objects containing information of cosmetics matching parameters.
___
```
await snail.cosmetics.get_all_cosmetics() -> list:
```
Gets a list of every single battle royale cosmetic.
###### Returns
List of all cosmetics that exist in [BRCosmetic](https://github.com/xMistt/snailapi/wiki/BRCosmetic) objects.
___
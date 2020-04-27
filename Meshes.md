# Meshes
___
```
await snail.meshes.get_all_meshes() -> list:
```
Gets a list of every mesh for skins and pickaxes.
###### Returns
List of all meshes that exist in [CosmeticMesh](https://github.com/xMistt/snailapi/wiki/CosmeticMesh) objects.
___
```
await snail.meshes.search_meshes(**search_parameters: dict) -> list:
```
Gets a list of every cosmetic that falls under a certain query.
###### Parameters
- `id` [str] (Optional) - ID of a cosmetic.
- `name` [str] (Optional) - Name of a cosmetic.
###### Raises
- `InvalidParameters` - If none or more than 1 parameters are provided.
- `NotFound` - If no cosmetics are found matching parameters.
###### Returns
List of [CosmeticMesh](https://github.com/xMistt/snailapi/wiki/CosmeticMesh) objects containing information of meshes matching parameters.
___
Here is how you can start using snailapi<br><br>
To begin, you need to import snailapi & create an instance of APIClient.
```
import snailapi

snail = snailapi.APIClient()
```
###### Attributes
- `cosmetics` - Instance of [Cosmetics](https://github.com/xMistt/snailapi/wiki/Cosmetics).
- `epic` - Instance of [EpicEndpoints](https://github.com/xMistt/snailapi/wiki/EpicEndpoints).
- `meshes` - Instance of [Meshes](https://github.com/xMistt/snailapi/wiki/Meshes).
___
```
- await snail.get_shop()
```
Gets a parsed version of the current battle royale shop (updates every day at UTC 0:00).
###### Returns
BRShop object containing featured, daily, specialFeatured and specialDaily.
___

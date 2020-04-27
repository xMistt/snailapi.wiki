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
- await snail.get_shop() -> BRShop:
```
Gets a parsed version of the current battle royale shop (updates every day at UTC 0:00).
###### Returns
[BRShop](https://github.com/xMistt/snailapi/wiki/BRShop) object containing featured, daily, specialFeatured and specialDaily.
___
```
- await snail.get_aes() -> list:
```
Gets all current dynamic AES keys. Returns None if there is no dynamic aes keys.
###### Returns
List containing [FortniteAES](https://github.com/xMistt/snailapi/wiki/FortniteAES) objects containing dynamic key information.
___


# EpicEndpoints
___
```
await snail.cosmetics.get_all_cosmetics_ids() -> list:
```
Gets a list of every cosmetics ID.
###### Returns
List of all cosmetics IDs.
___
```
await snail.epic.get_catalog() -> list:
```
Gets the catalog data from epic servers.
###### Returns
Raw catalog response of Epic Games API.
___
```
await snail.epic.get_cloudstorage(file_param: str = None) -> dict:
```
Gets the cloudstorage JSON or returns a certain file if specified.
###### Parameters
- `file_param` [str] (Optional) - File in cloudstorage to return.
###### Returns
Raw cloudstorage response of Epic Games API.
___
```
await snail.epic.get_keychain() -> list:
```
Gets the keychain data from epic servers.
###### Returns
Raw keychain response of Epic Games API.
___
```
await snail.epic.get_timeline() -> dict:
```
Gets the timeline/event flag data from epic servers.
###### Returns
Raw timeline response of Epic Games API.
___
### Get all ships
```csharp
var ships = Client.GetAllShips();
```
### Get a ship by name

The Client.GetShip method searches for a ship using it's English name, code, id, Japanese and Chinese name, in this order.

```csharp
var ship = Client.GetShip("takao");
// or for the real ones
var waifu = Client.GetWaifu("takao");
```

You can also search for a ship using only it's id / en,jp,cn,kr name / code

```csharp
// get ship by id
Client.GetShipById("200");
// by english,japanese,chinese,korean name
Client.GetShipByEnglishName("takao");
Client.GetShipByJapaneseName("高雄");
Client.GetShipByChineseName("獒");
Client.GetShipByKoreanName("타카오");
// by code
Client.GetShipByCode("IJN Takao");
```
## Available information about a ship
* `WikiUrl`
* `Id`
* `Names`
  * `en` - English
  * `code` - The ship's code, example: `IJN Takao`
  * `cn` - Chinese
  * `jp` - Japanese
  * `kr` - Korean
* `Class`
* `Nationality`
* `HullType`
* `Thumbnail`
* `Rarity`
* `Stars`
* `Stats`
* `Slots`
* `EnhanceValue`
* `ScrapValue`
* `Skills`
* `LimitBreaks`
* `Construction`
* `ObtainedFrom`
* `Skins`
* `Misc` - Miscellaneous
* `Gallery`

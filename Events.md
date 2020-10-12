### Get all events
```csharp
var events = Client.GetAllEvents();
```
## Information available for an Event
* `Name`
  * The english name for this event
* `NewShipsConstruction`
  * `Name`
    * The english name of this ship
  * `Rarity`
  * `Type`
  * `ConstructionTime`
  * `ConstructionChance`
  * `From`
    * if ship is not constructable, how to actually get it in the event
* `NewShipsSkins`
  * `Name`
  * `Rarity`
  * `Type`
  * `Series`
  * `SkinName`
  * `Currency`
  * `Price`
  * `IsLive2D`
  * `bgID`
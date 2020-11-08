## Create new client

### Using the database from the Internet

```csharp
using Jan0660.AzurAPINet;

AzurAPIClient Client = new AzurAPIClient(new AzurAPIClientOptions());
```

### Using local database download
[Download AzurAPI database](https://github.com/AzurAPI/azurapi-js-setup) 

Replace `DatabaseDirectory` with your path to the downloaded AzurAPI database with a slash at the end.
For example: `@"D:\00.code\azurapi-js-setup\"`

```csharp
using Jan0660.AzurAPINet;

AzurAPIClient Client = new AzurAPIClient(DatabaseDirectory,
                                         new AzurAPIClientOptions());
```

### Get a List<Ship> of all ships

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

You can also search for a ship using only it's id / en,ja,cn name / code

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
# Everything else this wrapper can do
Look at the sidebar or source code lol
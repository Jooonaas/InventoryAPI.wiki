# _InventoryAPI_

Diese Klasse beinhaltet jegliche Getter für die Datenbank (Query und Inventar Parser)


### Eigenschaften der Klasse
* `table_name` ist der name der Tabelle (wird im Konstruktor übergeben)


***
_Query um die Tabelle zu erstellen_

`getTableCreationQuery ()`


***
_Query um ein Inventar in die Tabelle einzutragen_


`getInventoryInsertQuery (inventory: Inventory)`

* `inventory` meint das Inventar Objekt, welches eingetragen wird


***
_Query um ein Inventar zu überschreiben_


`getInventoryUpdateQuery (inventory: Inventory)`

* `inventory` meint das Inventar Objekt, welches überschrieben wird


***
_Query um das ResultSet eines Inventares zu laden_


`getInventoryLoadQuery (owner: string, type: string)`

* `owner` meint den Owner / Besitzer des zu ladenen Inventars
* `type` meint den Types des zu ladenen Inventars


***
_Inventar parsen_


`getParsedInventory (result_set)`

* `result_set` meint das Objekt aus der Datenbank
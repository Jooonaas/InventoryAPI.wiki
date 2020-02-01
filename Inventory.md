# **InventoryAPI**

## _Inventory_
Die Inventory Klasse ist lediglich das Objekt, um Items zu speichern

Eigenschaften von `Inventory`
* `owner` meint den Inhaber / Besitzer des Inventars
* `type` meint den Type des Inventars
* `data` meint den JSON-String der Items

Die Eigenschaften werden im Konstruktor übergeben!
Ein Owner und Typ zusammen kombiniert dürfen nicht doppelt vorkommen!

***


_Item zu einem Inventar hinzufügen:_

`addItem (item_name: string, item_data)`


* `item_name` meint den Namen des Items
* `item_data` meint jegliche Eigenschaften des Items

Über diese Methode können keine bereits existierenden Eigenschaften verändert werden!


***
_Item aus einem Inventar entfernen_

`removeItem (item_name: string, item_amount: number)`


* `item_name` meint den Namen des Items
* `item_amount` ist die Anzahl, wie viele von dem jeweiligen Item entfernt werden

Die Anzahl eines Items kann nicht kleiner als 0 werden!


***
_Die Properties / Eigenschaften eines Items verändern_

`changeItem (item_name: string, item_data)`


* `item_name` meint den Namen des Items
* `item_data` meint die neuen properties

Über diese Methode können auch unter der Eigenschaft `amount` die Anzahl eines Items verändert werden


***
_Die Eigenschaften eines Items erhalten_

`getItem (item_name: string)`


* `item_name` meint den Namen des Items, dessen Eigenschaften zurückgegeben werden

Eine Eigenschaft, die jedes Item besitzt, ist `amount` und gibt die Anzahl jenes Items wieder


***
_Alle Items aus dem Inventar bekommen_

`getItems ()`

Dieses Array beinhaltet alle Items und derren Properties


***

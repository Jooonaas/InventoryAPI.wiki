# Willkommen auf der InventoryAPI Wiki

Diese API dient dazu, den jeweiligen Developern das speichern von Items etc. zu vereinfachen, bzw. unnötigen Aufwand zu ersparen.


***

## Installation
`npm install --save https://github.com/Jooonaas/InventoryAPI.git#master`


***


## Wie importiere ich die API nach der Installation?
* In `Typescript` mit `import 'inventory-api'`
* In `JavaScript` mit `require('inventory-api')`


***
Die API bietet zwei Klassen:
* `InventoryAPI` beinhaltet die jeweiligen Getter für die Datenbank [InventoryAPI](https://github.com/Jooonaas/InventoryAPI/wiki/InventoryAPI)
* `Inventory` beinhaltet die jeweiligen Eigenschaften eines Items [Inventory](https://github.com/Jooonaas/InventoryAPI/wiki/Inventory)

***
Die Verbindung zur Datenbank muss selber aufgebaut werden! Die API stellt lediglich die Getter für die Query bereit!
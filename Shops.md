# Overview
A shop is defined as an area ( X x Z meters ) around a center point. The default size for the shoparea is 10x10 meters.
Each shop can stock individual items, and it can restock items automatically.
To be able to interact with a shop the player has to be in the shoparea. Players will get notified when they enter a shoparea.

## Creating a new shop
* Move to the area where you want the shop to be.
* issue the command "/shop create <name of the shop>" e.g. "/shop create my cool shop"
* In return you will get the ShopID. You will need that later on.
* Your new shop is open for business! But it has no items in stock yet.

## Adding items to the shop
To add items to the shop you issue the command "/shop additem":
```
/shop additem [ShopID] [itemname] [InitialStock] [RestockCount] [RestockDelayInMinutes] [MaxStock] [Levelrequired] [CostPerItem]
```

so e.g.
```
/shop additem 1 keystone 2 1 60 4 0 500
```
will
* add 2 "keystone"s to shop 1 
* 1 keystone will be added to the shop every 60 minutes up to a maximum of 4
* Everyone can use this shop (Levelrequired is not used yet)
* Each keystone in the shop will cost 500 coins (skills will apply later)

## Interacting with the shop
Basically there are three commands for players to interact with shops:
* /shops - will show all known shops with their location and the distance to it
* /list [page] - will list the items the shop has in stock. Players see only the items of the current shpo, admins will see all items in all shops.
* /buy [amount] [itemnumber] - will buy [amount] number of [itemnumber] , if you have enough coins.




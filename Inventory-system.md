Creator : Lonvoyager

Namespace : Segritude.Inventory

Description:
The new inventory system is used for all types of inventories - from player to chests

It's based around Items - a class that implements a scriptable object and can be store in the inventory. An item is like a type, but you can make one faster and easier than coding another one. To create an item just go to folder Resources/Database/Item/ and right click there and select ->Create/Inventory/Item.

It will create a new Item asset, that you can edit in the inspector. The base item class is for dummy/crafting items, that don't need more info other than name and description. If you want to create an item with more info (eg. gun or armour) you need to create new class, that derives from Item and add the info that you want to store there (use Guidelines if you don't know how to add new data without breaking anything). Add `[CreateAssetMenu(menuName = "Inventory/NAMEOFYOURCLASS")]` just above the class declaration and you're ready to create your own type of item.

If you want to check if an item is of your custom item type, just use `if(someItem is yourItemClass)`.

An inventory consists of ItemStacks, which are bescly information what Item it is and how many of it.

Every object with a inventory should have a script that implements IInventoryHolder interface. That will allow it to be displayed (Generic inventory display not yet implemented).

If you want to use a actual inventory of IInventoryHolder, simply use it's Inventory property to access it.

`AddItem(item,amount)` will add an item to the inventory and automatically sort the item that was added.

`RemoveItem(item, amount)` will remove certain amount of given item type. It return an int, so you know how much of the item you actually removed (if you want to remove 150 and the player has only 120 it will remove all of it and return 120, but if the player has 200, it will remove 150 and return 150)

`RemoveStack(index)` will remove stack of given index (used mainly for UI)

`HasItem(item,amount)` will give you the information about player having or not having certain amount of certain item. If you want to check if the player has any amount of the item, just use `HasItem(item)`

Any of the methods above (excluding RemoveStack) can be used with item + amount, itemId + amount of itemStack

If you has the itemId and want to get the coresponding item, use the database system.
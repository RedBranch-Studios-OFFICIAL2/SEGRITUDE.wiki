Creator : Longvoyager
Namespace : Segritude, Segritude.Database

The database allows you to easily add and find object by an id and it's type.

You can get item from the database by using `Database<TYPE_OF_THE_ITEM>.Items[ID_OF_THE_ITEM]`.

Items can be added to the database by making a class that implements IDatabaseItem and derives from ScriptableObject and then placing one inside Resources/Database/NAME_OF_THE_TYPE/ folder.

If a class (eg. Gun) derives from a database item (eg. Item) it should be searched by the uppermost type (in this example Gun) and has to be placed in Resources/Database/Gun/ folder.

It's that easy!
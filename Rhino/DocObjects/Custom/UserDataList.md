# UserDataList

UserDataList
UserDataList class
Represents a collection of user data.

### Derived Classes:

Namespace: Rhino.DocObjects.Custom

## Properties (2)

Count
Number of UserData objects in this list.
Item
Retrieve through indexer. Read-only access.

## Methods (6)

Add(UserData userdata)
If the user-data is already in a different UserDataList, it will be removed from that list and added to this list.
Contains(Guid userdataId)
Checks for the existence of a specific type of user-data in this list Both .NET and native user-data is checked
Find(Type userdataType)
Finds a specific data type in this regulated collection.
GetEnumerator()
Get enumerator for UserDataList
Purge()
Removes all user data from this geometry.
Remove(UserData userdata)
Remove the user-data from this list

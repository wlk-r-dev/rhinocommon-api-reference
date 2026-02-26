# MaterialRefs

MaterialRefs
MaterialRefs class
If you are developing a high quality plug-in renderer, and a user is assigning a custom render material to this object, then add rendering material information to the MaterialRefs dictionary. Note to developers: As soon as the MaterialRefs dictionary contains items rendering material queries slow down. Do not populate the MaterialRefs dictionary when setting the MaterialIndex will take care of your needs.

### Derived Classes:

Namespace: Rhino.DocObjects

## Properties (5)

Count
Gets the number of elements contained in this dictionary
IsReadOnly
IDictionary required property, always returns False for this dictionary.
Keys
Gets an ICollection containing the plug-in Id's in this dictionary.
this[Guid
Gets or sets the element with the specified plug-in Id.
Values
Gets an ICollection containing the MaterialRef objects in this dictionary.

## Methods (11)

Add(KeyValuePair<Guid, MaterialRef> item)
Adds an item to this dictionary.
Add(Guid key, MaterialRef value)
Add or replace an element with the provided key and value to this dictionary.
Clear()
Removes all items from this dictionary.
Contains(KeyValuePair<Guid, MaterialRef> item)
Determines whether this dictionary contains a specific value.
ContainsKey(Guid key)
Determines whether this dictionary contains an MaterialRef with the specified plug-in id.
CopyTo(KeyValuePair<Guid, MaterialRef>[] array,Int32 arrayIndex)
Copies the elements of this dictionary to an System.Array, starting at a particular System.Array index.
Create(MaterialRefCreateParams createParams)
Call this method to create a MaterialRef which can be used when calling one of the Add methods.
GetEnumerator()
Returns an enumerator that iterates through this dictionary.
Remove(KeyValuePair<Guid, MaterialRef> item)
Removes the element with the specified plug-in id from the this dictionary.
Remove(Guid key)
Removes the MaterialRef with the specified plug-in Id from this dictionary.
TryGetValue(Guid key, out MaterialRef value)
Gets the value associated with the specified key.

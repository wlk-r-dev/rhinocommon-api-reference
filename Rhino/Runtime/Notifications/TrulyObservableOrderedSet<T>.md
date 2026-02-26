# TrulyObservableOrderedSet<T>

TrulyObservableOrderedSet<T>
TrulyObservableOrderedSet<T> class
An ordered set that notifies its subscribers whenever one of its INotifyPropertyChanged elements raises its PropertyChanged event.
This class prevents the removal of elements by assemblies they cannot be edited by. At the time of removal, each element's <b>IAssemblyRestrictedObject.Editable</b> method will be invoked, and if false, an InvalidOperationException will be thrown.

### Derived Classes:

Namespace: Rhino.Runtime.Notifications

## Constructors (2)

TrulyObservableOrderedSet<T>()
Creates an empty instance.
TrulyObservableOrderedSet<T>(IEnumerable<T> items)
Creates an instance with the given items.

## Properties (3)

Count
Returns the total number of items in the set.
IsReadOnly
Always returns false.
Item
Gets or replaces an element in the ordered set at the specified index.

## Methods (10)

Add(T item)
Adds an object to the end of the ordered set if the set does not already contain the item.
Clear()
Clears the ordered set.
Contains(T item)
Determines whether an element is in the set.
CopyTo(T[] array,Int32 arrayIndex)
Copies the values of the set to an array.
GetEnumerator()
Returns an enumerator that iterates through the set.
IndexOf(T item)
Searches for the specified object and returns the zero-based index of the first occurrence.
Insert(Int32 index, T item)
Inserts an element at the specified index.
Remove(T item)
Removes an element from the set.
RemoveAt(Int32 index)
Removes an element at the specified index from the set.
Sort(Func<T, TKey> keySelector,Boolean descending)
Sorts the set.

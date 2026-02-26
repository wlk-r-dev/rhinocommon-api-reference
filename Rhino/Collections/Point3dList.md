# Point3dList

Point3dList
Point3dList class
Represents a list of Point3d .
**Inheritence: RhinoList<Point3d>→Point3dList**

Derived Classes: Polyline
Namespace: Rhino.Collections

## Constructors (9)

Point3dList()
Initializes a new empty list with default capacity.
Point3dList(IEnumerable<Point3d> collection)
Initializes a new point list by copying the values from another set.
Point3dList(int initialCapacity)
Initializes a new point list with a preallocated initial capacity.
Point3dList(Point3d[] initialPoints)
Constructs a new point list from values in a point array.
RhinoList<T>()
Initializes a new, empty list.
RhinoList<T>(IEnumerable<T> collection)
Initializes this list as a shallow duplicate of another list, array or any other enumerable set of T.
RhinoList<T>(int amount, T defaultValue)
Initializes a new list with a specified amount of values.
RhinoList<T>(int initialCapacity)
Initializes an empty list with a certain capacity.
RhinoList<T>(RhinoList<T> list)
Initializes an new list by shallow duplicating another list.

## Properties (10)

BoundingBox
Even though this is a property, it is not a "fast" calculation. Every point is evaluated in order to get the bounding box of the list.
Capacity
Gets or sets the total number of elements the internal data structure can hold without resizing.
Count
Gets the number of elements actually contained in the List.
First
Gets or sets the first item in the list. This is synonymous to calling List[0].
Item
Gets or sets the element at the specified index.
Last
Gets or sets the last item in the list. This is synonymous to calling List[Count-1].
NullCount
Gets the number of None references (Nothing in Visual Basic) in this list. If T is a ValueType, this property always return zero.
X
Returns an indexer with all X coordinates in this list.
Y
Returns an indexer with all Y coordinates in this list.
Z
Returns an indexer with all Z coordinates in this list.

## Methods (64)

Add(Double x,Double y,Double z)
Adds a Point3d to the end of the list with given x,y,z coordinates.
Add(T item)
Adds an object to the end of the List.
AddRange(IEnumerable<T> collection)
Adds the elements of the specified collection to the end of the List.
AddRange(IEnumerable collection)
Adds the elements of the specified collection to the end of the List.
AsReadOnly()
Constructs a read-only wrapper of this class.
BinarySearch(Int32 index,Int32 count, T item, IComparer<T> comparer)
Searches the entire sorted List for an element using the specified comparer and returns the zero-based index of the element.
BinarySearch(T item, IComparer<T> comparer)
Searches the entire sorted List for an element using the specified comparer and returns the zero-based index of the element.
BinarySearch(T item)
Searches the entire sorted List for an element using the default comparer and returns the zero-based index of the element.
Clear()
Removes all elements from the List.
ClosestIndex(Point3d testPoint)
Finds the index of the point that is closest to a test point in this list.
ClosestIndexInList(IList<Point3d> list, Point3d testPoint)
Finds the index of the point in a list of points that is closest to a test point.
ClosestPointInList(IList<Point3d> list, Point3d testPoint)
Finds the point in a list of points that is closest to a test point.
Contains(T item)
Determines whether an element is in the List.
ConvertAll(Converter<T, TOutput> converter)
Aggregates all results of a conversion function over this table into a new list.
CopyTo(Int32 index, T[] array,Int32 arrayIndex,Int32 count)
Copies a range of elements from the List to a compatible one-dimensional array, starting at the specified index of the target array.
CopyTo(T[] array,Int32 arrayIndex)
Copies the entire List to a compatible one-dimensional array, starting at the specified index of the target array.
CopyTo(T[] array)
Copies the entire List to a compatible one-dimensional array, starting at the beginning of the target array.
Duplicate()
Returns a deep copy of this point list instance.
Duplicate()
Returns a shallow copy of this instance. If the generic type is comprised of only value types (struct, enum, ptr), then the result will be a deep copy.
Equals(Point3dList other)
Determines if the point lists are exactly equal.
Equals(Object obj)
Overrides the default object equality to compare lists by value.
Exists(Predicate<T> match)
Determines whether the List contains elements that match the conditions defined by the specified predicate.
Find(Predicate<T> match)
Searches for an element that matches the conditions defined by the specified predicate, and returns the first occurrence within the entire List.
FindAll(Predicate<T> match)
Retrieves all the elements that match the conditions defined by the specified predicate.
FindIndex(Predicate<T> match)
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the first occurrence within the entire List.
FindIndex(Int32 startIndex, Predicate<T> match)
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the first occurrence within the entire List.
FindIndex(Int32 startIndex,Int32 count, Predicate<T> match)
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the first occurrence within the range of elements in the List that extends from the specified index to the last element.
FindLast(Predicate<T> match)
Searches for an element that matches the conditions defined by the specified predicate, and returns the last occurrence within the entire List.
FindLastIndex(Predicate<T> match)
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the last occurrence within the entire List.
FindLastIndex(Int32 startIndex, Predicate<T> match)
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the last occurrence within the entire List.
FindLastIndex(Int32 startIndex,Int32 count, Predicate<T> match)
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the last occurrence within the entire List.
ForEach(Action<T> action)
Performs the specified action on each element of the List.
GetEnumerator()
Constructs an enumerator that is capable of iterating over all items in this list.
GetHashCode()
Creates a hash code for this object.
GetRange(Int32 index,Int32 count)
Constructs a shallow copy of a range of elements in the source List.
IndexOf(T item,Int32 index,Int32 count)
Searches for the specified object and returns the zero-based index of the first occurrence within the range of elements in the List that starts at the specified index and contains the specified number of elements.
IndexOf(T item,Int32 index)
Searches for the specified object and returns the zero-based index of the first occurrence within the range of elements in the List that extends from the specified index to the last element.
IndexOf(T item)
Searches for the specified object and returns the zero-based index of the first occurrence within the entire List.
Insert(Int32 index, T item)
Inserts an element into the List at the specified index.
InsertRange(Int32 index, IEnumerable<T> collection)
Inserts the elements of a collection into the List at the specified index.
LastIndexOf(T item,Int32 index,Int32 count)
Searches for the specified object and returns the zero-based index of the last occurrence within the range of elements in the List that contains the specified number of elements and ends at the specified index.
LastIndexOf(T item,Int32 index)
Searches for the specified object and returns the zero-based index of the last occurrence within the range of elements in the List that extends from the first element to the specified index.
LastIndexOf(T item)
Searches for the specified object and returns the zero-based index of the last occurrence within the entire List.
RemapIndex(Int32 index)
Remap an index in the infinite range onto the List index range.
Remove(T item)
Removes the first occurrence of a specific object from the List.
RemoveAll(Predicate<T> match)
Removes the all the elements that match the conditions defined by the specified predicate.
RemoveAt(Int32 index)
Removes the element at the specified index of the List.
RemoveNulls()
Removes all elements from the List that are None references (Nothing in Visual Basic). This function will not do anything if T is not a Reference type.
RemoveRange(Int32 index,Int32 count)
Removes a range of elements from the List.
Reverse()
Reverses the order of the elements in the entire List.
Reverse(Int32 index,Int32 count)
Reverses the order of the elements in the specified range.
SetAllX(Double xValue)
Set all the X values for the points to a single value
SetAllY(Double yValue)
Set all the Y values for the points to a single value
SetAllZ(Double zValue)
Set all the Z values for the points to a single value
Sort()
Sorts the elements in the entire List using the default comparer.
Sort(Comparison<T> comparison)
Sorts the elements in the entire list using the specified comparer.
Sort(IComparer<T> comparer)
Sorts the elements in the entire list using the specified System.Comparison(T)
Sort(Double[] keys)
Sort this list based on a list of numeric keys of equal length. The keys array will not be altered.
Sort(Int32 index,Int32 count, IComparer<T> comparer)
Sorts the elements in a range of elements in list using the specified comparer.
Sort(Int32[] keys)
Sort this list based on a list of numeric keys of equal length. The keys array will not be altered.
ToArray()
Constructs an array that contains all items in this list.
Transform(Transform xform)
Applies a transform to all the points in the list.
TrimExcess()
Sets the capacity to the actual number of elements in the List, if that number is less than a threshold value.
TrueForAll(Predicate<T> match)
Determines whether every element in the List matches the conditions defined by the specified predicate.

# IndexPair

Rhino
/
IndexPair
IndexPair struct
Represents two indices: I and J.

### Derived Classes:

Namespace: Rhino

## Constructors (1)

IndexPair(int i, int j)
Initializes a new instance of <b>IndexPair</b> with two indices.

## Properties (4)

Count
Returns the amount of elements in this pair of indices, which is always 2.
I
Gets or sets the first, I index.
Item
Gets or sets a particular index of this structure. Only 0 and 1 are valid indices.
J
Gets or sets the second, J index.

## Methods (4)

Contains(Int32 item)
Determines whether the <b>IndexPair</b> contains a specific value.
CopyTo(Int32[] array,Int32 arrayIndex)
Copies the elements of the <b>IndexPair</b> to an <b>T:System.Array</b> , starting at a particular <b>T:System.Array</b> index.
GetEnumerator()
Gets an enumerator that goes over <b>I</b> and <b>J</b> , in this order.
IndexOf(Int32 item)
Determines the index of a specific item in <b>IndexPair</b> .

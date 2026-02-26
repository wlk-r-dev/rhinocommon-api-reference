# RefitTrimSectionMode

RefitTrimSectionMode
RefitTrimSectionMode enum
The mode for dividing the surface into sections

### Derived Classes:

Namespace: Rhino.Geometry
Values (4)
NoSections = 0
just output one "upper" and one "lower" surface
DivideAtInputKnots = 1
divide into sections at each of the input surface's existing knots
DivideAtAddedKnots = 2
Yes, divide into sections at each of the "nKnot" added knot values
DivideAtAllKnots = 3
Yes, divide into sections at ALL knot values (i.e. both 1 and 2)

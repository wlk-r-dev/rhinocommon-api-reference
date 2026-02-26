# SubDCreationOptions.InteriorCreaseOption

SubDCreationOptions.InteriorCreaseOption
SubDCreationOptions.InteriorCreaseOption enum
Specifies the test used to determine when an interior mesh edge generates an interior SubD creased edge.

### Derived Classes:

Namespace: Rhino.Geometry
Values (3)
Unset = 0
The interior crease test is not defined.
None = 1
No interior creases.
AtMeshDoubleEdge = 2
An interior mesh double edge will create an interior SubD creased edge. An interior mesh double edge occurs when the sides of two mesh faces have have distinct vertex indices and identical vertex locations.

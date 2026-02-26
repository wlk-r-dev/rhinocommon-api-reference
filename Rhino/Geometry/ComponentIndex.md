# ComponentIndex

ComponentIndex
ComponentIndex struct
Represents an index of an element contained in another object.

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (1)

ComponentIndex(ComponentIndexType type, int index)
Construct component index with a specific type/index combination

## Properties (4)

ComponentIndexType
The interpretation of Index depends on the Type value. Type m_index interpretation (0 based indices) no_type used when context makes it clear what array is being index brep_vertex Brep.m_V[] array index brep_edge Brep.m_E[] array index brep_face Brep.m_F[] array index brep_trim Brep.m_T[] array index brep_loop Brep.m_L[] array index mesh_vertex Mesh.m_V[] array index meshtop_vertex MeshTopology.m_topv[] array index meshtop_edge MeshTopology.m_tope[] array index mesh_face Mesh.m_F[] array index idef_part InstanceDefinition.m_object_uuid[] array index polycurve_segment PolyCurve::m_segment[] array index dim_linear_point LinearDimension2::POINT_INDEX dim_radial_point RadialDimension2::POINT_INDEX dim_angular_point AngularDimension2::POINT_INDEX dim_ordinate_point OrdinateDimension2::POINT_INDEX dim_text_point TextEntity2 origin point.
Index
The interpretation of m_index depends on the m_type value. m_type m_index interpretation (0 based indices) no_type used when context makes it clear what array is being index brep_vertex Brep.m_V[] array index brep_edge Brep.m_E[] array index brep_face Brep.m_F[] array index brep_trim Brep.m_T[] array index brep_loop Brep.m_L[] array index mesh_vertex Mesh.m_V[] array index meshtop_vertex MeshTopology.m_topv[] array index meshtop_edge MeshTopology.m_tope[] array index mesh_face Mesh.m_F[] array index idef_part InstanceDefinition.m_object_uuid[] array index polycurve_segment PolyCurve::m_segment[] array index dim_linear_point LinearDimension2::POINT_INDEX dim_radial_point RadialDimension2::POINT_INDEX dim_angular_point AngularDimension2::POINT_INDEX dim_ordinate_point OrdinateDimension2::POINT_INDEX dim_text_point TextEntity2 origin point.
IsSet
True if <b>ComponentIndexType</b> is set to a value between <b>ComponentIndexType.BrepVertex</b> and <b>ComponentIndexType.DimLeaderPoint</b> .
Unset
The unset value of component index.

## Methods (5)

CompareTo(ComponentIndex other)
Compares this <b>ComponentIndex</b> with another <b>ComponentIndex</b> .
Equals(ComponentIndex other)
Determines whether the specified <b>ComponentIndex</b> is equal to the current <b>ComponentIndex</b> , comparing by value.
Equals(Object obj)
Determines whether the specified <b>object</b> is equal to the current <b>ComponentIndex</b> , comparing by value.
GetHashCode()
Computes the hash code for this <b>ComponentIndex</b> object.
IsUnset()
Return True is this component index is the same as the Unset component index

## Operators (6)

operator!=
Determines whether two ComponentIndexes have different values.
operator<
Determines whether the first <b>ComponentIndex</b> comes before the second.
operator<=
Determines whether the first <b>ComponentIndex</b> comes before the second, or it is equal to it.
operator==
Determines whether two ComponentIndexes have equal values.
operator>
Determines whether the first <b>ComponentIndex</b> comes after the second.
operator>=
Determines whether the first <b>ComponentIndex</b> comes after the second, or it is equal to it.

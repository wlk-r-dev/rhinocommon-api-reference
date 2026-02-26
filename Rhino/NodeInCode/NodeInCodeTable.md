# NodeInCodeTable

NodeInCodeTable
NodeInCodeTable class
Permits rapid access to references to all Grasshopper functions.
**Inheritence: DynamicObject→NodeInCodeTable**


### Derived Classes:

Namespace: Rhino.NodeInCode

## Constructors (1)

NodeInCodeTable(IEnumerable<ComponentFunctionInfo> items)
Instantiates the table. Users of RhinoCommon do not typically need to call this constructor.

## Properties (1)

Count
Returns the amount of items in this table.

## Methods (7)

Add(ComponentFunctionInfo item)
Adds, or replaces a new instance of component function information.
Contains(String fullName)
Check whether node is registered in this table or not
GetDynamicMemberNames()
Returns all additional names in the table.
GetDynamicMembers()
Returns component info for all additional names in the table.
TryGetIndex(GetIndexBinder binder,Object[] indexes,Object result)
Gets the ComponentFunctionInfo at
TryGetMember(GetMemberBinder binder,Object result)
Dynamically binds the table to property-like access via its item names.
TryInvokeMember(InvokeMemberBinder binder,Object[] args,Object result)
Dynamically invokes a member of the table.

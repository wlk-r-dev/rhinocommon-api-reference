# CustomObjectGrips

CustomObjectGrips
CustomObjectGrips class

### Derived Classes:

Namespace: Rhino.DocObjects.Custom

## Constructors (1)

CustomObjectGrips()

## Properties (4)

GripCount
GripsMoved
If GripsMoved is True if some of the grips have ever been moved GripObject.NewLocation() sets GripsMoved=true.
NewLocation
True if some of the grips have been moved. GripObject.NewLocation() sets NewLocation=true. Derived classes can set NewLocation to False after updating temporary display information.
OwnerObject
Owner of the grips.

## Methods (14)

AddGrip(CustomGripObject grip)
Dispose()
Dispose(Boolean disposing)
Dragging()
Determines if grips are currently being dragged.
Grip(Int32 index)
NeighborGrip(Int32 gripIndex,Int32 dr,Int32 ds,Int32 dt,Boolean wrap)
Get neighbors.
NewGeometry()
If the grips control just one object, then override NewGeometry(). When NewGeometry() is called, return new geometry calculated from the current grip locations. This happens once at the end of a grip drag.
NurbsSurface()
If the grips control a NURBS surface, this returns a pointer to that surface. You can look at but you must NEVER change this surface.
NurbsSurfaceGrip(Int32 i,Int32 j)
If the grips are control points of a NURBS surface, then this gets the index of the grip that controls the (i,j)-th CV.
OnDraw(GripsDrawEventArgs args)
Draws the grips. In your implementation, override this if you need to draw dynamic elements and then call this base implementation to draw the grips themselves.
OnReset()
Resets location of all grips to original spots and cleans up stuff that was created by dynamic dragging. This is required when dragging is canceled or in the Copy command when grips are "copied". The override should clean up dynamic workspace stuff.
OnResetMeshes()
Just before Rhino turns off object grips, it calls this function. If grips have modified any display meshes, they must override this function and restore the meshes to their original states.
OnUpdateMesh(MeshType meshType)
Just before Rhino shades an object with grips on, it calls this method to update the display meshes. Grips that modify surface or mesh objects must override this function and modify the display meshes here.
RegisterGripsEnabler(TurnOnGripsEventHandler enabler,Type customGripsType)

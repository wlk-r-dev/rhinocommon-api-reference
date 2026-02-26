# UnknownUserData

UnknownUserData
UnknownUserData class
Represents user data with unknown origin.
**Inheritence: Rhino.DocObjects.Custom.UserData→UnknownUserData**


### Derived Classes:

Namespace: Rhino.DocObjects.Custom

## Constructors (2)

UnknownUserData(IntPtr pointerNativeUserData)
Constructs a new unknown data entity.
UserData()
Initializes a new instance of the UserData class

## Properties (3)

Description
Descriptive name of the user data.
ShouldWrite
If you want to save this user data in a 3dm file, override ShouldWrite and return true. If you do support serialization, you must also override the Read and Write functions.
Transform
Updated if user data is attached to a piece of geometry that is transformed and the virtual OnTransform() is not overridden. If you override OnTransform() and want Transform to be updated, then call the base class OnTransform() in your override. The default constructor sets Transform to the identity.

## Methods (9)

Copy(CommonObject source,CommonObject destination)
Expert user tool that copies user data that has a positive CopyCount from the source object to a destination object. Generally speaking you don't need to use Copy(). Simply rely on things like the copy constructors to do the right thing.
Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
MoveUserDataFrom(CommonObject objectWithUserData)
Moves the user data from objectWithUserData to a temporary data storage identified by the return Guid. When MoveUserDataFrom returns, the objectWithUserData will not have any user data.
MoveUserDataTo(CommonObject objectToGetUserData,Guid id,Boolean append)
Moves the user data.
See for more information.
OnDuplicate(UserData source)
Is called when the object is being duplicated.
OnTransform(Transform transform)
Is called when the object associated with this data is transformed. If you override this function, make sure to call the base class if you want the stored Transform to be updated.
Read(BinaryArchiveReader archive)
Reads the content of this data from a stream archive.
Write(BinaryArchiveWriter archive)
Writes the content of this data to a stream archive.

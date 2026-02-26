# RhinoCore

RhinoCore
RhinoCore class
Represents an instance of RhinoCore.DLL.

### Derived Classes:

Namespace: Rhino.Runtime.InProcess

## Constructors (4)

RhinoCore()
Initializes a new instance of the <b>RhinoCore</b> class.
RhinoCore(string[] args, WindowStyle windowStyle, IntPtr hostWnd)
Initializes a new instance of the <b>RhinoCore</b> class.
RhinoCore(string[] args, WindowStyle windowStyle)
Initializes a new instance of the <b>RhinoCore</b> class.
RhinoCore(string[] args)
Initializes a new instance of the <b>RhinoCore</b> class.

## Methods (7)

Dispose()
IDisposable implementation
DoEvents()
If a Rhino owned window is active processes all Windows messages currently in the message queue.
DoIdle()
Processes all Rhino Idle tasks.
InvokeInHostContext(Func<T> func)
Invokes function in Host context
InvokeInHostContext(Action action)
Invokes action in Host context
RaiseIdle()
Raises the Idle event.
Run()
Runs RhinoApp Message loop

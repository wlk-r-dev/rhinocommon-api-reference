# RhinoAccoountsProgressInfo

RhinoAccoountsProgressInfo
RhinoAccoountsProgressInfo class
This class is designed to convey the progress of an asynchronous operation through .NET's IProgress{T} interface. It can be used by callers of such tasks to relay the tasks' progress, as well as useful metadata information that may be of interest.

### Derived Classes:

Namespace: Rhino.Runtime.RhinoAccounts

## Constructors (1)

RhinoAccoountsProgressInfo(ProgressState state, Dictionary<object, object> metadata, string customDescription)
Creates a new instance.

## Properties (3)

Description
A localized description of the state that may be shown to the user of the application.
object>
Any metadata of interest that may be used by the caller of a task.
State
The state to report.

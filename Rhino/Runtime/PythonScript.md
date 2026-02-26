# PythonScript

PythonScript
PythonScript class
Represents a Python script.

### Derived Classes:

Namespace: Rhino.Runtime

## Constructors (1)

PythonScript()
Initializes a new instance of the <b>PythonScript</b> class.

## Properties (5)

ContextId
Gets or sets a context unique identified.
Output
Gets or sets the Python script "print()" target.
By default string output goes to the Rhino.RhinoApp.Write function. Set Output if you want to redirect the output from python to a different function while this script executes.
ScriptContextCommand
Command associated with this script. Used for localiation
ScriptContextDoc
object set to variable held in scriptcontext.doc.
SearchPaths
Get/Set additional search paths used by the python interpreter

## Methods (19)

AddRuntimeAssembly(Assembly assembly)
Add assembly to list of assemblies used by python
Compile(String script)
Compiles a class in a quick-to-execute proxy.
ContainsVariable(String name)
Determines if the main scripting context has a variable with a name.
Create()
Constructs a new Python script context.
CreateTextEditorControl(String script, Action<string> helpcallback)
Creates a control where the user is able to type Python code.
EvaluateExpression(String statements,String expression)
Evaluates statements and an expression in the main scripting context.
ExecuteFile(String path)
Executes a Python file. The file is executed in a new, __main__ scope.
ExecuteFileInScope(String path)
Executes a Python file in the calling script scope. All old variables are kept.
ExecuteScript(String script)
Executes a Python string.
GetSearchPaths()
Protected helper function for static SearchPaths
GetStackTraceFromException(Exception ex)
Retrieves a meaningful representation of the call stack.
GetVariable(String name)
Gets the object associated with a variable name in the main scripting context.
GetVariableNames()
Retrieves all variable names in the script.
RemoveVariable(String name)
Removes a defined variable from the main scripting context.
RuntimeAssemblies()
Get list of assemblies used by python for library browser and inclusion into the runtime
SetIntellisenseVariable(String name,Object value)
Sets a variable for runtime introspection.
SetSearchPaths(String[] paths)
Protected helper function for static SearchPaths
SetupScriptContext(Object doc)
Setups the script context. Use a RhinoDoc instance unless unsure.
SetVariable(String name,Object value)
Sets a variable with a name and an object. Object can be None (Nothing in Visual Basic).

# AssemblyResolver

AssemblyResolver
AssemblyResolver class
Assembly Resolver for the Rhino App Domain.

### Derived Classes:

Namespace: Rhino.Runtime

## Constructors (1)

AssemblyResolver()
Initializes a new instance of the AssemblyResolver class

## Properties (2)

CurrentDomainAssemblyResolve
Standard resolver function used by Rhino in execution context. This is added to the Current <b>AppDomain.AssemblyResolve</b> .
CurrentDomainReflectionOnlyAssemblyResolve
Standard resolver function used by Rhino in reflection-only context. This is added to the Current <b>AppDomain.ReflectionOnlyAssemblyResolve</b> .

## Methods (2)

AddSearchFile(String file)
Register another file with the Assembly Resolver. File must be a .NET assembly, so it should probably be a dll, rhp or exe.
AddSearchFolder(String folder)
Register a custom folder with the Assembly Resolver. Folders will be searched recursively, so this could potentially be a very expensive operation. If at all possible, you should consider only registering individual files.

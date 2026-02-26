# ParticleSystem

ParticleSystem
ParticleSystem class

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (1)

ParticleSystem()
Initializes a new instance of the ParticleSystem class

## Properties (3)

BoundingBox
DisplaySizesInWorldUnits
DrawRequiresDepthSorting

## Methods (5)

Add(Particle particle)
Adds a particle to this ParticleSystem. A Particle can only be in one system at a time. If the Particle already exists in a different system, this function will return false. You should remove the particle from the other system first before adding it.
Clear()
Remove all Particles from this system.
GetEnumerator()
Remove(Particle particle)
Removes a single particle from this system.
Update()
Calls Update on every particle in the system.

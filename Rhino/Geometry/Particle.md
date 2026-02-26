# Particle

Particle
Particle class
Represents a simple particle. This base class only defines position and display properties (size, color, bitmap id). You will most likely create a class that derives from this particle class to perform some sort of physical simulation (movement over time or frames).

### Derived Classes:

Namespace: Rhino.Geometry

## Constructors (1)

Particle()
Initializes a new instance of the <b>Particle</b> class.

## Properties (6)

Color
DisplayBitmapIndex
Index
Index in ParentSystem for this Particle. Can change when the particle system is modified.
Location
3d Location of the Particle.
ParentSystem
Gets the parent particle system of this particle.
Size

## Methods (1)

Update()
Base class implementation does nothing.

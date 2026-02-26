# ScaleValue

Rhino
/
ScaleValue
ScaleValue class
Represents a scale with associated LengthValues and string representations of the scale. This allows for going back and forth from numerical representations of a scale and a string representation without "guessing" at the initial scale.

### Derived Classes:

Namespace: Rhino

## Constructors (1)

ScaleValue()
Default constructor

## Properties (2)

LeftToRightScale
LeftLengthValue / RightLengthValue
RightToLeftScale
RightLengthValue / LeftLengthValue

## Methods (7)

Create(LengthValue left, LengthValue right, ScaleStringFormat format)
Create from 2 length values
Create(String s, StringParserSettings ps)
Create from string
Dispose()
actively reclaim native allocated ON_SacleValue*
IsUnset()
Test IsUnset
LeftLengthValue()
Get the Left LengthValue from Scale
OneToOne()
Make a new ScaleValue set to OneToOne
RightLengthValue()
Get the Right LengthValue from Scale

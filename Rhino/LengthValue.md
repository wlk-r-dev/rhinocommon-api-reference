# LengthValue

Rhino
/
LengthValue
LengthValue class
Represents a length with an associated unit system and a string representation of that length. This allows for going back and forth from numerical representation of a length and a string representation without "guessing" at the initial string

### Derived Classes:

Namespace: Rhino

## Constructors (1)

LengthValue()
Initializes a new instance of the LengthValue class

## Properties (6)

ContextAngleUnitSystem
Returns the context AngleUnitSystem from this LengthValue's ParseSettings
ContextLocaleId
returns the context LocaleId from this LengthValue
LengthString
Return length as a string
LengthStringFormat
Returns the StringFormat from this LengthValue
ParseSettings
Parse settings
UnitSystem
UnitSystem used by this LengthValue

## Methods (9)

ChangeLength(Double newLength)
Changes the numeric value in a LengthValue and leaves all of the other info unchanged UnitSystem, ParseSettings and StringFormat stay as they were
ChangeUnitSystem(UnitSystem newUnits)
Change the UnitSystem of a LengthValue The numeric value of Length is scaled by new_us / current unit system so that the absolute length stays the same
Create(Double length, UnitSystem us, StringFormat format,UInt32 localeId)
Create from Length and UnitSystem
Create(Double length, UnitSystem us, StringFormat format)
Create from Length and UnitSystem
Create(String s, StringParserSettings ps,Boolean parsedAll)
Create from string
Dispose()
actively reclaim native allocated ON_LenghtValue*
IsUnset()
Test IsUnset
Length()
Length value in this instance's current unit system
Length(UnitSystem units)
Length value in a given unit system

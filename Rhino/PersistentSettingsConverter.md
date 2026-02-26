# PersistentSettingsConverter

Rhino
/
PersistentSettingsConverter
PersistentSettingsConverter class
Used to convert string to string lists and string dictionaries and back to strings again.

### Derived Classes:

Namespace: Rhino

## Constructors (1)

PersistentSettingsConverter()
Initializes a new instance of the PersistentSettingsConverter class

## Methods (10)

IsStringDictionary(String s)
Determines if the string value is formatted as a key value pair string list.
IsStringList(String s)
Determines if the string value is formatted as a string list.
ToString(KeyValuePair<string, string>[] value)
Converts a key value string pair array to a properly formatted string dictionary XML string.
ToString(Double value)
Converts a double value to a string.
ToString(String[] values)
Converts a string array to a properly formatted string list XML string.
TryParseDouble(String s,Double value)
Converts the string representation of a number to its double-precision floating-point number equivalent. A return value indicates whether the conversion succeeded or failed. system culture.
TryParseEnum(Type type,String enumValueName,Int32 value)
Converts an enumerated value name to its integer equivalent.
TryParseEnum(Type type,String intValueAsString,String value)
Converts an enumerated value string (integer as string) to a enumerated value name.
TryParseStringDictionary(String s, out KeyValuePair<string, string>[] value)
Attempts to convert a string to a key value string pair array.
TryParseStringList(String s,String[] value)
Attempts to convert a string to a string value list.

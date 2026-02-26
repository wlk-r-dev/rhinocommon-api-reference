# PersistentSettings

Rhino
/
PersistentSettings
PersistentSettings class
A dictionary of SettingValue items.

### Derived Classes:

Namespace: Rhino

## Constructors (1)

PersistentSettings(SerializationInfo info, StreamingContext context)

## Properties (5)

ChildKeys
Gets a collection containing the keys in the settings dictionary.
HiddenFromUserInterface
If False then values will appear in the EditOptions window
Keys
Gets a collection containing the keys in the settings dictionary.
RhinoAppSettings
StringListRootKey
Adding this string to a string list when calling SetStringList will cause the ProgramData setting to get inserted at that location in the list.

## Methods (157)

AddChild(String key)
Call this method to add a new child key, if the key is exists then the existing key is returned otherwise a new empty <b>PersistentSettings</b> child key is added and the new settings are returned.
ClearChangedFlag()
ContainsChangedValues()
ContainsModifiedValues(PersistentSettings allUserSettings)
DeleteChild(String key)
Call this method to delete a child settings key.
DeleteItem(String key)
FromPlugInId(Guid pluginId)
GetBool(String key,Boolean defaultValue, IEnumerable<string> legacyKeyList)
GetBool(String key,Boolean defaultValue)
GetBool(String key)
GetByte(String key,Byte defaultValue, IEnumerable<string> legacyKeyList)
GetByte(String key,Byte defaultValue)
GetByte(String key)
GetChar(String key,Char defaultValue, IEnumerable<string> legacyKeyList)
GetChar(String key,Char defaultValue)
GetChar(String key)
GetChild(String key)
Call this method to get a nested settings <b>PersistentSettings</b> instance, will throw a <b>KeyNotFoundException</b> exception if the key does not exist.
GetColor(String key, Color defaultValue, IEnumerable<string> legacyKeyList)
GetColor(String key, Color defaultValue)
GetColor(String key, Color? defaultValue, IEnumerable<string> legacyKeyList)
GetColor(String key, Color? defaultValue)
GetColor(String key)
GetDate(String key,DateTime defaultValue, IEnumerable<string> legacyKeyList)
GetDate(String key,DateTime defaultValue)
GetDate(String key)
GetDouble(String key,Double defaultValue, IEnumerable<string> legacyKeyList)
GetDouble(String key,Double defaultValue)
GetDouble(String key)
GetEnumValue(String key, T defaultValue)
Gets a stored enumerated value using a custom key, or return default value if not found.
GetEnumValue(String key)
Get a stored enumerated value using a custom key.
GetEnumValue(T defaultValue)
Get a stored enumerated value, or return default value if not found
GetGuid(String key,Guid defaultValue, IEnumerable<string> legacyKeyList)
GetGuid(String key,Guid defaultValue)
GetGuid(String key)
GetInteger(String key,Int32 defaultValue, IEnumerable<string> legacyKeyList)
GetInteger(String key,Int32 defaultValue,Int32 bound,Boolean boundIsLower)
GetInteger(String key,Int32 defaultValue,Int32 lowerBound,Int32 upperBound)
GetInteger(String key,Int32 defaultValue)
GetInteger(String key)
GetPoint(String key,Point defaultValue, IEnumerable<string> legacyKeyList)
GetPoint(String key,Point defaultValue)
GetPoint(String key)
GetPoint3d(String key, Point3d defaultValue, IEnumerable<string> legacyKeyList)
GetPoint3d(String key, Point3d defaultValue)
GetPoint3d(String key)
GetRectangle(String key, Rectangle defaultValue, IEnumerable<string> legacyKeyList)
GetRectangle(String key, Rectangle defaultValue)
GetRectangle(String key)
GetSettingIsHiddenFromUserInterface(String key, IEnumerable<string> legacyKeyList)
Values read from all users settings files will be marked as read-only which will cause any future calls to Set... to fail.
GetSettingIsHiddenFromUserInterface(String key)
Values read from all users settings files will be marked as read-only which will cause any future calls to Set... to fail.
GetSettingIsReadOnly(String key)
Values read from all users settings files will be marked as read-only which will cause any future calls to Set... to fail.
GetSettingType(String key)
Gets the type of the last value passed to Set... or Get... for the specified setting.
GetSize(String key, Size defaultValue, IEnumerable<string> legacyKeyList)
GetSize(String key, Size defaultValue)
GetSize(String key)
GetString(String key,String defaultValue, IEnumerable<string> legacyKeyList)
GetString(String key,String defaultValue)
GetString(String key)
GetStringDictionary(String key, KeyValuePair<string, string>[] defaultValue, IEnumerable<string> legacyKeyList)
GetStringDictionary(String key, KeyValuePair<string, string>[] defaultValue)
GetStringDictionary(String key)
GetStringList(String key,String[] defaultValue, IEnumerable<string> legacyKeyList)
GetStringList(String key,String[] defaultValue)
GetStringList(String key)
GetUnsignedInteger(String key,UInt32 defaultValue, IEnumerable<string> legacyKeyList)
GetUnsignedInteger(String key,UInt32 defaultValue)
GetUnsignedInteger(String key)
GetValidator(String key)
Provides a way to find a ready-to-use validator for the PersistentSetting class for the given the key, or obtaining null.
HideSettingFromUserInterface(String key)
RegisterSettingsValidator(String key, EventHandler<PersistentSettingsEventArgs<T>> validator)
Sets a validator for a given key.
Note to implementers: parameter T should be one of the supported types for the PersistentSettings class and should match the type associated with the key.
This method allows to use anonymous methods and lambda expressions.
SetBool(String key,Boolean value)
SetByte(String key,Byte value)
SetChar(String key,Char value)
SetColor(String key, Color value)
SetColor(String key, Color? value)
SetDate(String key,DateTime value)
SetDefault(String key, Color value)
SetDefault(String key, Color? value)
SetDefault(String key, KeyValuePair<string, string>[] value)
SetDefault(String key, Point3d value)
SetDefault(String key, Rectangle value)
SetDefault(String key, Size value)
SetDefault(String key,Boolean value)
SetDefault(String key,Byte value)
SetDefault(String key,Char value)
SetDefault(String key,DateTime value)
SetDefault(String key,Double value)
SetDefault(String key,Point value)
SetDefault(String key,Guid value)
SetDefault(String key,Int32 value)
SetDefault(String key,String value)
SetDefault(String key,String[] value)
SetDouble(String key,Double value)
SetEnumValue(String key, T value)
Set an enumerated value in the settings using a custom key
SetEnumValue(T enumValue)
Set an enumerated value in the settings.
SetGuid(String key,Guid value)
SetInteger(String key,Int32 value)
SetPoint(String key,Point value)
SetPoint3d(String key, Point3d value)
SetRectangle(String key, Rectangle value)
SetSize(String key, Size value)
SetString(String key,String value)
SetStringDictionary(String key, KeyValuePair<string, string>[] value)
SetStringList(String key,String[] value)
Including a item with the value of StringListRootKey will cause the ProgramData value to get inserted at that location in the list when calling GetStringList.
SetUnsignedInteger(String key,UInt32 value)
TryGetBool(String key,Boolean value, IEnumerable<string> legacyKeyList)
TryGetBool(String key,Boolean value)
TryGetByte(String key,Byte value, IEnumerable<string> legacyKeyList)
TryGetByte(String key,Byte value)
TryGetChar(String key,Char value, IEnumerable<string> legacyKeyList)
TryGetChar(String key,Char value)
TryGetChild(String key, out PersistentSettings value)
Call this method to get a nested settings <b>PersistentSettings</b> instance, will return True if the key exists and value was set otherwise; will return False and value will be set to null.
TryGetColor(String key, out Color value, IEnumerable<string> legacyKeyList)
TryGetColor(String key, out Color value)
TryGetColor(String key, out Color? value, IEnumerable<string> legacyKeyList)
TryGetColor(String key, out Color? value)
TryGetDate(String key,DateTime value, IEnumerable<string> legacyKeyList)
TryGetDate(String key,DateTime value)
TryGetDefault(String key, out Color value)
TryGetDefault(String key, out Point3d value)
TryGetDefault(String key, out Rectangle value)
TryGetDefault(String key, out Size value)
TryGetDefault(String key,Boolean value)
TryGetDefault(String key,Byte value)
TryGetDefault(String key,Char value)
TryGetDefault(String key,DateTime value)
TryGetDefault(String key,Double value)
TryGetDefault(String key,Int32 value)
TryGetDefault(String key,String value)
TryGetDefault(String key,String[] value)
TryGetDouble(String key,Double value, IEnumerable<string> legacyKeyList)
TryGetDouble(String key,Double value)
TryGetEnumValue(String key, out T enumValue)
Attempt to get the stored value for an enumerated setting using a custom key. Note: the enumerated value ALWAYS gets assigned! Be sure to check for success of this method to prevent erroneous use of the value.
TryGetGuid(String key,Guid value, IEnumerable<string> legacyKeyList)
TryGetGuid(String key,Guid value)
TryGetInteger(String key,Int32 value, IEnumerable<string> legacyKeyList)
TryGetInteger(String key,Int32 value)
TryGetPoint(String key,Point value, IEnumerable<string> legacyKeyList)
TryGetPoint(String key,Point value)
TryGetPoint3d(String key, out Point3d value, IEnumerable<string> legacyKeyList)
TryGetPoint3d(String key, out Point3d value)
TryGetRectangle(String key, out Rectangle value, IEnumerable<string> legacyKeyList)
TryGetRectangle(String key, out Rectangle value)
TryGetSettingIsHiddenFromUserInterface(String key,Boolean value, IEnumerable<string> legacyKeyList)
Values read from all users settings files will be marked as read-only which will cause any future calls to Set... to fail.
TryGetSettingIsHiddenFromUserInterface(String key,Boolean value)
Values read from all users settings files will be marked as read-only which will cause any future calls to Set... to fail.
TryGetSettingIsReadOnly(String key,Boolean value)
Values read from all users settings files will be marked as read-only which will cause any future calls to Set... to fail.
TryGetSettingType(String key,Type type)
Get the type of the last value passed to Set... or Get... for the specified setting.
TryGetSize(String key, out Size value, IEnumerable<string> legacyKeyList)
TryGetSize(String key, out Size value)
TryGetString(String key,String value, IEnumerable<string> legacyKeyList)
TryGetString(String key,String value)
TryGetStringDictionary(String key, out KeyValuePair<string, string>[] value, IEnumerable<string> legacyKeyList)
TryGetStringDictionary(String key, out KeyValuePair<string, string>[] value)
TryGetStringList(String key,String[] value, IEnumerable<string> legacyKeyList)
TryGetStringList(String key,String[] value)
TryGetUnsignedInteger(String key,UInt32 value, IEnumerable<string> legacyKeyList)
TryGetUnsignedInteger(String key,UInt32 value)

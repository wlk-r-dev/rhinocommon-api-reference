# Font

Font
Font class
Defines a format for text.

### Derived Classes:

Namespace: Rhino.DocObjects

## Constructors (3)

Font(string familyName, FontWeight weight, FontStyle style, bool underlined, bool strikethrough)
Font(string familyName, FontWeight weight, FontStyle style, FontStretch stretch, bool underlined, bool strikethrough)
Font(string familyName)

## Properties (24)

Bold
Description
Returns a long description that includes family, face, weight, stretch and style information. Generally not useful for finding matching fonts.
EnglishFaceName
Returns English Face name
EnglishFamilyName
EnglishQuartetName
FaceName
Returns Face name
FamilyName
FamilyPlusFaceName
Returns concatenated Family and Face names
IsEngravingFont
IsInstalled
Is this font installed on the system
IsSimulated
IsSingleStrokeFont
IsSymbolFont
Italic
LogfontName
Returns Windows LOGFONT Face name
PointSize
PostScriptName
Returns the Font PostScriptName - "Apple font name"
QuartetName
RichTextFontName
Returns the Font RichTextFontName used in RTF strings: {\\fonttbl...{\\fN RichTextFontName;}...}
Stretch
Strikeout
Style
Underlined
Weight

## Methods (7)

AvailableFontFaceNames()
FromQuartetProperties(String quartetName,Boolean bold,Boolean italic)
GetObjectData(SerializationInfo info,StreamingContext context)
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
GetSubstituteFont()
If this font is not installed on the system, try to find a substitute
InstalledFonts()
InstalledFonts(String familyName)
InstalledFontsAsQuartets()

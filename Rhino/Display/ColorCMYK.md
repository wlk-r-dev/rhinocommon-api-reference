# ColorCMYK

ColorCMYK
ColorCMYK struct
Represents a CMYK (Cyan, Magenta, Yellow, Key) color with double precision floating point channels. CMYK colors are used primarily in printing environments as they provide a good simulation of physical ink.

### Derived Classes:

Namespace: Rhino.Display

## Constructors (4)

ColorCMYK(Color rgb)
Initializes a new instance of ColorCMYK that is equivalent to an ARGB color.
ColorCMYK(double alpha, double cyan, double magenta, double yellow, double key)
Initializes a new instance of ColorCMYK with custom channel values.
ColorCMYK(double cyan, double magenta, double yellow, double key)
Initializes a new instance of ColorCMYK with custom channel values.
ColorCMYK(double cyan, double magenta, double yellow)
Initializes a new instance of ColorCMYK with custom channel values. The cyan, magenta and yellow values will be adjusted based on their combined darkness.

## Properties (5)

A
Gets or sets the Alpha channel value. Alpha channels are limited to the 0~1 range.
C
Gets or sets the Cyan channel value. Cyan channels are limited to the 0~1 range.
K
Gets or sets the Key channel value. Key channels are limited to the 0~1 range.
M
Gets or sets the Magenta channel value. Magenta channels are limited to the 0~1 range.
Y
Gets or sets the Yellow channel value. Yellow channels are limited to the 0~1 range.

## Methods (6)

CreateFromHSL(ColorHSL hsl)
Constructs the nearest CMYK equivalent of an HSL color.
CreateFromHSV(ColorHSV hsv)
Constructs the nearest CMYK equivalent of an HSV color.
CreateFromLAB(ColorLAB lab)
Constructs the nearest CMYK equivalent of a LAB color.
CreateFromLCH(ColorLCH lch)
Constructs the nearest CMYK equivalent of a LCH color.
CreateFromRGBA(ColorRGBA rgba)
Create the nearest CMYK equivalent of a RGBA color.
CreateFromXYZ(ColorXYZ xyz)
Constructs the nearest CMYK equivalent of an XYZ color.

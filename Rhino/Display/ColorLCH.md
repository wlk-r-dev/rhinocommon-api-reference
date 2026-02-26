# ColorLCH

ColorLCH
ColorLCH struct
Represents an LCH (Lightness, A, B) color with double precision floating point channels. LCH colors (also sometimes called CIELUV) are transformation of the 1931 CIE XYZ color space, in order to approach perceptual uniformity. They are primarily used in computer graphics which deal with colored lights.

### Derived Classes:

Namespace: Rhino.Display

## Constructors (3)

ColorLCH(Color rgb)
Constructs a new instance of ColorLCH that is equivalent to an ARGB color.
ColorLCH(double alpha, double lightness, double chroma, double hue)
Constructs a new instance of ColorLCH with custom channel values.
ColorLCH(double lightness, double chroma, double hue)
Constructs a new instance of ColorLCH with custom channel values.

## Properties (4)

A
Gets or sets the Alpha channel. The Alpha channel is limited to the 0~1 range.
C
Gets or sets the Chroma channel. Chroma is defined from -1.0 to +1.0.
H
Gets or sets the Hue channel. The hue channel is limited to the 0~360 degree range.
L
Gets or sets the Lightness channel.

## Methods (6)

CreateFromCMYK(ColorCMYK cmyk)
Create the nearest LCH equivalent of a CMYK color.
CreateFromHSL(ColorHSL hsl)
Create the nearest LCH equivalent of an HSL color.
CreateFromLAB(ColorLAB lab)
Create the nearest LCH equivalent of a LAB color.
CreateFromRGBA(ColorRGBA rgb)
Create the nearest LCH equivalent of an RGBA color.
CreateFromXYZ(ColorXYZ xyz)
Create the nearest LCH equivalent of an XYZ color.
MakePositive()
Ensure the Chromaticity of this color is positive.

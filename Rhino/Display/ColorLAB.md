# ColorLAB

ColorLAB
ColorLAB struct
Represents a LAB (Lightness, A, B) color with double precision floating point channels. LAB colors are based on nonlinearly compressed CIE XYZ color space coordinates. The A and B parameters of a LAB color represent the opponents.

### Derived Classes:

Namespace: Rhino.Display

## Constructors (3)

ColorLAB(Color rgb)
Constructs a new instance of ColorLAB that is equivalent to an ARGB color.
ColorLAB(double alpha, double lightness, double a, double b)
Constructs a new instance of ColorLAB with custom channel values.
ColorLAB(double lightness, double a, double b)
Constructs a new instance of ColorLAB with custom channel values.

## Properties (4)

A
Gets or sets the Base channel. The channel is limited to -1~+1.
Alpha
Gets or sets the Alpha channel. The channel is limited to 0~1.
B
Gets or sets the Opponent channel. The channel is limited to -1~+1.
L
Gets or sets the lightness channel. The channel is limited to 0~1.

## Methods (6)

CreateFromCMYK(ColorCMYK cmyk)
Create the nearest LAB equivalent of a CMYK color.
CreateFromHSL(ColorHSL hsl)
Create the nearest LAB equivalent of an HSL color.
CreateFromHSV(ColorHSV hsv)
Constructs the nearest LAB equivalent of an HSV color.
CreateFromLCH(ColorLCH lch)
Create the nearest LAB equivalent of an LCH color.
CreateFromRGBA(ColorRGBA rgb)
Create the nearest LAB equivalent of an RGBA color.
CreateFromXYZ(ColorXYZ xyz)
Create the nearest LAB equivalent of an XYZ color.

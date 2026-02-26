# ColorHSL

ColorHSL
ColorHSL struct
Represents an HSL (Hue, Saturation, Luminance) color with double precision floating point channels. HSL colors are used primarily in Graphical User Interface environments as they provide a very natural approach to picking colors.

### Derived Classes:

Namespace: Rhino.Display

## Constructors (3)

ColorHSL(Color rgb)
Constructs a new instance of ColorHSL that is equivalent to an ARGB color.
ColorHSL(double alpha, double hue, double saturation, double luminance)
Constructs a new instance of ColorHSL with custom channel values.
ColorHSL(double hue, double saturation, double luminance)
Constructs a new instance of ColorHSL with custom channel values.

## Properties (4)

A
Gets or sets the alpha channel value. Alpha channels are limited to a 0~1 range.
H
Gets or sets the hue channel value. Hue channels rotate between 0.0 and 1.0.
L
Gets or sets the luminance channel value. Luminance channels are limited to a 0~1 range.
S
Gets or sets the saturation channel value. Saturation channels are limited to a 0~1 range.

## Methods (7)

CreateFromCMYK(ColorCMYK cmyk)
Create the nearest HSL equivalent of a CMYK color.
CreateFromHSV(ColorHSV hsv)
Constructs the nearest HSL equivalent of an HSV color.
CreateFromLAB(ColorLAB lab)
Create the nearest HSL equivalent of a LAB color.
CreateFromLCH(ColorLCH lch)
Create the nearest HSL equivalent of a LCH color.
CreateFromRGBA(ColorRGBA rgba)
Create the nearest HSL equivalent of a RGBA color.
CreateFromXYZ(ColorXYZ xyz)
Create the nearest HSL equivalent of an XYZ color.
ToArgbColor()
Convert HSL color to an equivalent System.Drawing.Color.

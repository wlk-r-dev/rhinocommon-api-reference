# ColorHSV

ColorHSV
ColorHSV struct
Represents an HSV (Hue, Saturation, Value) color with double precision floating point channels. HSV colors (also sometimes called HSB, where B means Brightness) are similar to HSL colors in that they represent colors in a cylindrical color space, and are intended to provide intuitive means to edit the brightness of a particular color over RGB color space where each color channel would need to be modified to affect the color brightness.

### Derived Classes:

Namespace: Rhino.Display

## Constructors (3)

ColorHSV(Color rgb)
Constructs a new instance of ColorHSV that is equivalent to an ARGB color.
ColorHSV(double alpha, double hue, double saturation, double value)
Constructs a new instance of ColorHSV with custom channel values.
ColorHSV(double hue, double saturation, double value)
Constructs a new instance of ColorHSV with custom channel values.

## Properties (4)

A
Gets or sets the alpha channel value. Alpha channels are limited to a 0~1 range.
H
Gets or sets the hue channel value. Hue channels rotate between 0.0 and 1.0.
S
Gets or sets the saturation channel value. Saturation channels are limited to a 0~1 range.
V
Gets or sets the value (brightness) channel value. Value channels are limited to a 0~1 range.

## Methods (7)

CreateFromCMYK(ColorCMYK cmyk)
Create the nearest HSV equivalent of a CMYK color.
CreateFromHSL(ColorHSL hsl)
Constructs the nearest HSV equivalent of an HSL color.
CreateFromLAB(ColorLAB lab)
Create the nearest HSV equivalent of a LAB color.
CreateFromLCH(ColorLCH lch)
Create the nearest HSV equivalent of a LCH color.
CreateFromRGBA(ColorRGBA rgba)
Create the nearest HSV equivalent of a RGBA color.
CreateFromXYZ(ColorXYZ xyz)
Create the nearest HSV equivalent of an XYZ color.
ToArgbColor()
Convert HSV color to an equivalent System.Drawing.Color.

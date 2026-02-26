# ColorXYZ

ColorXYZ
ColorXYZ struct
Represents an XYZ (Hue, Saturation, Luminance) color with double precision floating point channels. XYZ colors are based on the CIE 1931 XYZ color space standard and they mimic the natural sensitivity of cones in the human retina.

### Derived Classes:

Namespace: Rhino.Display

## Constructors (3)

ColorXYZ(Color rgb)
Constructs a new instance of ColorXYZ that is equivalent to an ARGB color.
ColorXYZ(double alpha, double x, double y, double z)
Constructs a new instance of ColorXYZ with custom channel values.
ColorXYZ(double x, double y, double z)
Constructs a new instance of ColorXYZ with custom channel values.

## Properties (4)

A
Gets or set the Alpha channel value. Channel will be limited to 0~1.
X
Gets or set the X channel value. Channel will be limited to 0~1.
Y
Gets or set the Y channel value. Channel will be limited to 0~1.
Z
Gets or set the Z channel value. Channel will be limited to 0~1.

## Methods (6)

CreateFromCMYK(ColorCMYK cmyk)
Create the nearest XYZ equivalent of a CMYK color.
CreateFromHSL(ColorHSL hsl)
Create the nearest XYZ equivalent of an HSL color.
CreateFromHSV(ColorHSV hsv)
Constructs the nearest XYZ equivalent of an HSV color.
CreateFromLAB(ColorLAB lab)
Create the nearest XYZ equivalent of a Lab color.
CreateFromLCH(ColorLCH lch)
Create the nearest XYZ equivalent of an LCH color.
CreateFromRGBA(ColorRGBA rgba)
Create the nearest XYZ equivalent of a RGBA color.

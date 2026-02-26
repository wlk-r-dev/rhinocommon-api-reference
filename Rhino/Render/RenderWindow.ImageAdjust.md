# RenderWindow.ImageAdjust

RenderWindow.ImageAdjust
RenderWindow.ImageAdjust class
Class to set image adjusting settings to a RenderWindow. This can't be directly created. Instead, one should use RenderWindow.GetAdjust() to get an ImageAdjust instance that can be modified, then passed into RenderWindow.SetAdjust() to update image adjusting settings.1

### Derived Classes:

Namespace: Rhino.Render

## Properties (2)

Dither
Set the Dithering method to use when adjusting the RenderWindow content.
Gamma
Set the gamma value. The inverse of this will be used to apply gamma correction to the RenderWindow RGBA channel when necessary.

# DisplayMaterial

DisplayMaterial
DisplayMaterial class

### Derived Classes:

Namespace: Rhino.Display

## Constructors (6)

DisplayMaterial()
Constructs a default material.
DisplayMaterial(Color diffuse, Color specular, Color ambient, Color emission, double shine, double transparency)
Constructs a material with custom properties.
DisplayMaterial(Color diffuse, double transparency)
Constructs a default material with a specific diffuse color and transparency.
DisplayMaterial(Color diffuse)
Constructs a default material with a specific diffuse color.
DisplayMaterial(DisplayMaterial other)
Duplicate another material.
DisplayMaterial(Material material)

## Properties (13)

Ambient
Gets or sets the Ambient color of the Material. The alpha component of the color will be ignored.
BackAmbient
Gets or sets the Ambient color of the back side of the Material. The alpha component of the color will be ignored.
BackDiffuse
Gets or sets the Diffuse color of the back side of the Material. The alpha component of the color will be ignored.
BackEmission
Gets or sets the Emissive color of the back side of the Material. The alpha component of the color will be ignored.
BackShine
Gets or sets the shine factor of the back side of the material (0.0 to 1.0)
BackSpecular
Gets or sets the Specular color of the back side of the Material. The alpha component of the color will be ignored.
BackTransparency
Gets or sets the transparency of the back side material (0.0 = opaque to 1.0 = transparent)
Diffuse
Gets or sets the Diffuse color of the Material. The alpha component of the color will be ignored.
Emission
Gets or sets the Emissive color of the Material. The alpha component of the color will be ignored.
IsTwoSided
Shine
Gets or sets the shine factor of the material (0.0 to 1.0)
Specular
Gets or sets the Specular color of the Material. The alpha component of the color will be ignored.
Transparency
Gets or sets the transparency of the material (0.0 = opaque to 1.0 = transparent)

## Methods (14)

Dispose()
Dispose(Boolean disposing)
GetBitmapTexture(Boolean front)
GetBumpTexture(Boolean front)
Gets the bump texture for this display material.
GetEnvironmentTexture(Boolean front)
GetTransparencyTexture(Boolean front)
SetBitmapTexture(Texture texture,Boolean front)
SetBitmapTexture(String filename,Boolean front)
SetBumpTexture(Texture texture,Boolean front)
SetBumpTexture(String filename,Boolean front)
SetEnvironmentTexture(Texture texture,Boolean front)
SetEnvironmentTexture(String filename,Boolean front)
SetTransparencyTexture(Texture texture,Boolean front)
SetTransparencyTexture(String filename,Boolean front)

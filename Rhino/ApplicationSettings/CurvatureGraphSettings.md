# CurvatureGraphSettings

CurvatureGraphSettings
CurvatureGraphSettings class
Contains static methods and properties to modify curvature graph commands.

### Derived Classes:

Namespace: Rhino.ApplicationSettings

## Constructors (1)

CurvatureGraphSettings()
Initializes a new instance of the CurvatureGraphSettings class

## Properties (8)

CurveHairColor
Gets or sets the curve hair color;
HairDensity
Gets or sets the hair density;
HairScale
Gets or sets the hair scale;
SampleDensity
Gets or sets the sampling density;
SrfUHair
Gets or sets the surface U hairs are on;
SrfVHair
Gets or sets the surface V hairs are on;
SurfaceUHairColor
Gets or sets the surface U hair color;
SurfaceVHairColor
Gets or sets the surface V hair color;

## Methods (4)

GetCurrentState()
Gets the current settings of the application.
GetDefaultState()
Gets the factory settings of the application.
RestoreDefaults()
Commits the default settings as the current settings.
UpdateFromState(CurvatureGraphSettingsState state)
Sets all settings to a particular defined joined state.

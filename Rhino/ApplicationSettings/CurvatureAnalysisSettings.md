# CurvatureAnalysisSettings

CurvatureAnalysisSettings
CurvatureAnalysisSettings class
Contains static methods and properties to modify curvature analysis-related commands.

### Derived Classes:

Namespace: Rhino.ApplicationSettings

## Constructors (1)

CurvatureAnalysisSettings()
Initializes a new instance of the CurvatureAnalysisSettings class

## Properties (5)

GaussRange
Gets or sets the Gaussian curvature range.
MaxRadiusRange
Gets or sets the Maximum Radius curvature range.
MeanRange
Gets or sets the Mean curvature range.
MinRadiusRange
Gets or sets the Minimum Radius curvature range.
Style
Gets or sets the curvature analysis style.

## Methods (5)

CalculateCurvatureAutoRange(IEnumerable<Mesh> meshes, ref CurvatureAnalysisSettingsState settings)
GetCurrentState()
Gets the current settings of the application.
GetDefaultState()
Gets the factory settings of the application.
RestoreDefaults()
Commits the default settings as the current settings.
UpdateFromState(CurvatureAnalysisSettingsState state)
Sets all settings to a particular defined joined state.

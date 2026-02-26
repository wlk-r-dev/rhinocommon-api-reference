# LicenseData

LicenseData
LicenseData class
Zoo plug-in license data.

### Derived Classes:

Namespace: Rhino.PlugIns

## Constructors (7)

LicenseData()
Public constructor.
LicenseData(string productLicense, string serialNumber, string licenseTitle, LicenseBuildType buildType, int licenseCount, DateTime? expirationDate, Icon productIcon, bool requiresOnlineValidation, bool isUpgradeFromPreviousVersion)
Public constructor
LicenseData(string productLicense, string serialNumber, string licenseTitle, LicenseBuildType buildType, int licenseCount, DateTime? expirationDate, Icon productIcon)
Public constructor
LicenseData(string productLicense, string serialNumber, string licenseTitle, LicenseBuildType buildType, int licenseCount, DateTime? expirationDate)
Public constructor
LicenseData(string productLicense, string serialNumber, string licenseTitle, LicenseBuildType buildType, int licenseCount)
Public constructor
LicenseData(string productLicense, string serialNumber, string licenseTitle, LicenseBuildType buildType)
Public constructor
LicenseData(string productLicense, string serialNumber, string licenseTitle)
Public constructor

## Properties (11)

BuildType
The build of the product that this license work with. When your product requests a license from the Zoo, it will specify one of these build types.
DateToExpire
The date and time the license is set to expire. This is provided by the plug in that validated the license. This time value should be in Coordinated Universal Time (UTC).
ErrorMessage
Error message set by calls to callback functions
IsUpgradeFromPreviousVersion
Set to True if this license requires a previous version license to be entered. Caller must also pass VerifyPreviousVersionLicenseDelegate to GetLicense/AskUserForLicense.
LicenseCount
The number of instances supported by this license. This is provided by the plug in that validated the license.
LicenseExpires
LicenseTitle
The title of the license. This is provided by the plug-in that validated the license. (e.g. "Rhinoceros 6.0 Commercial")
ProductIcon
The product's icon. This will displayed in the "license" page in the Options dialog. Note, this can be null. Note, LicenseData creates it's own copy of the icon.
ProductLicense
The actual product license. This is provided by the plug-in that validated the license.
RequiresOnlineValidation
Set to True if this license requires online validation. Caller must also pass VerifyOnlineValidationCodeDelegate to GetLicense/AskUserForLicense
SerialNumber
The "for display only" product license. This is provided by the plug-in that validated the license.

## Methods (5)

Dispose()
IsNotValid(LicenseData data)
Indicates whether a LicenseData object is either None or invalid.
IsValid()
Public validator.
IsValid(LicenseData data)
Indicates whether a LicenseData object is not None and valid.
IsValid(Boolean ignoreExpirationDate)

# ZooClientParameters

ZooClientParameters
ZooClientParameters class
ZooClientParameters is a read-only set of parameters that control the flow of licensing inside ZooClient. Because this class flows through a number of other classes, functions, and UI, it is read-only so that inadvertent changes are not made to the data as it propagates from the caller.

### Derived Classes:

Namespace: Rhino.Runtime

## Constructors (1)

ZooClientParameters(Guid productGuid, Guid licenseGuid, string productTitle, int productBuildType, LicenseCapabilities capabilities, string licenseEntryTextMask, string productPath, object parentWindow, LicenseTypes selectedLicenseType, ValidateProductKeyDelegate validateProductKey, OnLeaseChangedDelegate onLeaseChangedDelegate, VerifyLicenseKeyDelegate verifyLicenseKeyDelegate, VerifyPreviousVersionLicenseDelegate verifyPreviousVersionLicenseKeyDelegate)
ZooClientParameters Constructor

## Properties (10)

Capabilities
LicenseCapabilities flags that set options for how licenses can be obtained for this product
LicenseEntryTextMask
Text mask in the form @"RH4A-AAAA-AAAA-AAAA-AAAA-AAAA" that informs the user what numbers they are looking for
LicenseGuid
Guid used by ZooClient to identify the license saved by ZooClient. This differs from ProductGuid because different versions of a plug-in with the same Plug-in ID may need different licenses.
OnLeaseChanged
Delegate called by ZooClient when a cloud zoo lease is changed
ParentWindow
Parent window assigned to any licensing dialogs that appear. If null, the Rhino main window is used.
ProductBuildType
Product build type. Must be one of LicenseBuildType values.
ProductGuid
Guid used by ZooClient to identify the plug-in requesting a license from ZooClient. This Guid may be used by different versions of the plug-in. If different licenses are used by different versions of the plug-in, the plug-in must also specify a LicenseGuid.
ProductPath
Path to the application calling ZooClient
ProductTitle
Title of the product, "Rhinoceros 6" for example.
SelectedLicenseType
License type selected by default when user is prompted to enter a license key

## Methods (2)

VerifyLicenseKey(String licenseKey,String validationCode,DateTime validationCodeInstallDate,Boolean gracePeriodExpired, out LicenseData licenseData)
Called by GetLicense to ensure that the license key entered by the user is legitimate and can be used.
VerifyPreviousVersionLicense(String license,String previousVersionLicense,String errorMessage)
When a caller calls GetLicense, ZooClient may call VerifyPreviousVersionLicense to ensure previousVersionLicense is legitimate and can be used to upgrade license.

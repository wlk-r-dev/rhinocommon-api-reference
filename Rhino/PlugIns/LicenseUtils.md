# LicenseUtils

LicenseUtils
LicenseUtils class
License Manager Utilities.

### Derived Classes:

Namespace: Rhino.PlugIns

## Constructors (1)

LicenseUtils()
Initializes a new instance of the LicenseUtils class

## Methods (22)

AskUserForLicense(Int32 productType,Boolean standAlone,Object parentWindow,String textMask, ValidateProductKeyDelegate validateProductKeyDelegate, OnLeaseChangedDelegate onLeaseChangedDelegate,String product_path,String product_title,Guid pluginId,Guid licenseId, LicenseCapabilities capabilities)
This version of Rhino.PlugIns.LicenseUtils.AskUserForLicense is used by Rhino C++ plug-ins.
AskUserForLicense(Int32 productType,Boolean standAlone,Object parentWindow,String textMask, ValidateProductKeyDelegate validateProductKeyDelegate, OnLeaseChangedDelegate onLeaseChangedDelegate, VerifyLicenseKeyDelegate verifyLicenseKeyDelegate, VerifyPreviousVersionLicenseDelegate verifyPreviousVersionLicenseKeyDelegate,String product_path,String product_title,Guid pluginId,Guid licenseId, LicenseCapabilities capabilities)
CheckInLicense(Guid productId)
Checks in a previously checked out license to the Zoo server from which it was checked out.
CheckOutLicense(Guid productId)
Checks out a license that is on loan from a Zoo server on a permanent basis.
ConvertLicense(Guid productId)
Converts a product license from a standalone node to a network node.
DeleteLicense(Guid productId)
Deletes a license along with its license file.
Echo(String message)
Test connectivity with the Zoo.
GetLicense(ValidateProductKeyDelegate validateProductKeyDelegate, OnLeaseChangedDelegate leaseChangedDelegate,Int32 product_type,Int32 capabilities,String textMask,String product_path,String product_title,Guid pluginId,Guid licenseId)
This version of Rhino.PlugIns.LicenseUtils.GetLicense is used by Rhino C++ plug-ins.
GetLicense(ValidateProductKeyDelegate validateProductKeyDelegate, OnLeaseChangedDelegate leaseChangedDelegate, VerifyLicenseKeyDelegate verifyLicenseKeyDelegate, VerifyPreviousVersionLicenseDelegate verifyPreviousVersionLicenseKeyDelegate,Int32 product_type,Int32 capabilities,String textMask,String product_path,String product_title,Guid pluginId,Guid licenseId)
GetLicenseCapabilities(Int32 filter)
Converts an integer to a LicenseCapabilities flag
GetLicenseStatus()
Returns the current status of every license for UI purposes.
GetLicenseType(Guid productId)
Returns the contentType of a specified product license
GetOneLicenseStatus(Guid productid)
Returns the current status of a license for UI purposes.
Initialize()
Initializes the license manager.
IsCheckOutEnabled()
Returns whether or not license checkout is enabled.
LicenseOptionsHandler(Guid pluginId,Guid licenseId,String productTitle,Boolean standAlone)
LoginToCloudZoo()
LogoutOfCloudZoo()
ReturnLicense(Guid productId)
OBSOLETE - REMOVE WHEN POSSIBLE.
ShowBuyLicenseUi(Guid productId)
ShowLicenseValidationUi(String cdkey)
ShowLicenseValidationUi
ShowRhinoExpiredMessage(Mode mode,Int32 result)
Show Rhino or Beta expired message

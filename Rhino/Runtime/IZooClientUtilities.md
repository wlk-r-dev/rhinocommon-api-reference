# IZooClientUtilities

IZooClientUtilities
IZooClientUtilities interface
Interface implemented in ZooClient and added to Rhino via dependency injection

### Derived Classes:

Namespace: Rhino.Runtime

## Properties (3)

LoggedInUserAvatar
Returns the logged in user's avatar picture. Returns a default avatar if the user does not have an avatar or if the avatar could not be fetched.
LoggedInUserName
Returns the name of the logged in user, or None if the user is not logged in.
UserIsLoggedIn
Returns True if the user is logged in; else returns false. A logged in user does not guarantee that the auth tokens managed by the CloudZooManager instance are valid.

## Methods (22)

AskUserForLicense(Object verify, ZooClientParameters parameters)
CheckInLicense(Object verify,Guid productId)
Checks in a checked out license to the owning Zoo.
CheckOutLicense(Object verify,Guid productId)
Checks out a loaned out license from the owning Zoo.
ConvertLicense(Object verify,Guid productId)
Converts a standalone license to a network license.
DeleteLicense(Object verify,Guid productId)
31-Mar-2015 Dale Fugier, http://mcneel.myjetbrains.com/youtrack/issue/MR-1725 Deletes a license along with its license file.
Echo(Object verify,String message)
GetCurrentTime()
Gets the current time, trying to access an NTP server before using local time.
GetLicense(Object verify, ZooClientParameters parameters)
GetLicenseStatus(Object verify)
Returns the current status of every license for ui purposes
GetLicenseType(Object verify,Guid productId)
Returns the type of a specified product license
GetOneLicenseStatus(Object verify,Guid productId)
Returns the current status of a license for ui purposes
GetRegisteredOwnerInfo(Object verify,Guid productId,String registeredOwner,String registeredOrganization)
Returns the registered owner and organization of a license 4-Sept-2014 Dale Fugier, http://mcneel.myjetbrains.com/youtrack/issue/RH-28623
Initialize(Object verify)
IsCheckOutEnabled(Object verify)
Returns whether or not license checkout is enabled
LicenseOptionsHandler(Object verify, ZooClientParameters parameters)
LoginToCloudZoo()
Logs the user in to the cloud zoo. This logs out the current user and voids any existing leases.
LogoutOfCloudZoo()
Logs the user out of the cloud zoo. This logs out the current user and voids any existing leases.
ReturnLicense(Object verify,Guid productId)
ReturnLicense(Object verify,String productPath,Guid productId)
ShowBuyLicenseUi(Object verify,Guid productId)
ShowLicenseValidationUi(Object verify,String cdkey)
Shows user interface to validate and register a license. Returns True if the license is successfully validated; False otherwise
ShowRhinoExpiredMessage(Mode mode,Int32 result)

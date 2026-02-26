# LicenseStatus

LicenseStatus
LicenseStatus class
LicenseStatus class.

### Derived Classes:

Namespace: Rhino.PlugIns

## Constructors (1)

LicenseStatus()
Public constructor.

## Properties (13)

BuildType
The build contentType of the product, where: 100 = A release build, either commercial, education, NFR, etc. 200 = A evaluation build 300 = A beta build, such as a WIP.
CheckOutExpirationDate
The date and time the checked out license will expire. Note, this is only set if m_license_type = Standalone or CloudZoo and if "limited license checkout" was enabled on the Zoo server in the case of Standalone. Note, date and time is in local time coordinates.
CloudZooLeaseExpiration
Returns the expiration date of the lease this instance represents.
CloudZooLeaseIsValid
Returns True if the Cloud Zoo Lease represented by this instance is actively being managed by the Cloud Zoo Manager; else returns false.
ExpirationDate
The date and time the license will expire. This value can be None if: 1.) The license contentType is "Standalone" and the license does not expire. 2.) The license contentType is "Network". 3.) The license contentType is "NetworkCheckedOut" and the checkout does not expire Note, date and time is in local time coordinates.
LicenseTitle
The title of the license. (e.g. "Rhinoceros 6.0 Commercial")
LicenseType
The license contentType. (e.g. Standalone, Network, etc.)
PluginId
The ID of the plug-in that owns this license information
ProductIcon
The product's icon. Note, this can be null.
ProductId
The id of the product or plug in.
RegisteredOrganization
The registered organization of the product (e.g. "Robert McNeel and Associates")
RegisteredOwner
The registered owner of the product. (e.g. "Dale Fugier")
SerialNumber
The "for display only" product license or serial number.

# LicenseCapabilities

LicenseCapabilities
LicenseCapabilities enum
Controls the buttons that will appear on the license notification window that is displayed if a license for the requesting product is not found. Note, the "Close" button will always be displayed.

### Derived Classes:

Namespace: Rhino.PlugIns
Available since: 5.5
Values (10)
NoCapabilities = 0x0
Only the "Close" button will be displayed
CanBePurchased = 0x1
Shows "Buy a license" button
CanBeSpecified = 0x2
OBSOLETE: Shows ""Enter a license" and "Use a Zoo" buttons. Use SupportsStandalone | SupportsZoo instead.
CanBeEvaluated = 0x4
Shows "Evaluate" button
EvaluationIsExpired = 0x8
Shows "Evaluate" button disabled
SupportsRhinoAccounts = 0x10
Supports getting a license from a Cloud Zoo / Rhino Account
SupportsStandalone = 0x20
Supports single-computer licensing
SupportsZooPerUser = 0x40
Supports getting a license from a Zoo server
SupportsZooPerCore = 0x80
Supports getting a license from a Zoo server
SupportsLicenseDiscovery = 0x100
Supports license discovery API flow

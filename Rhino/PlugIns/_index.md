# Rhino.PlugIns

## Types (35)

- [[CustomRenderSaveFileTypes]]
- [[DescriptionType]] — Rhino plug-in developer information fields.
- [[DigitizerPlugIn]] — A Rhino plug-in that interfaces with 3-D digitizing or input devices.
- [[FileExportPlugIn]] — Rhino plug-in that exports data from Rhino to other file formats; can support more than one format.
- [[FileImportPlugIn]] — Rhino plug-in that imports data from other file formats into Rhino; can support more that one format.
- [[FileTypeList]]
- [[LicenseBuildType]] — License build contentType enumerations.
- [[LicenseCapabilities]] — Controls the buttons that will appear on the license notification window that is displayed if a license for the requesti
- [[LicenseChangedEventArgs]]
- [[LicenseData]] — Zoo plug-in license data.
- [[LicenseIdAttribute]]
- [[LicenseLease]] — LicenseLease represents a lease returned from the Cloud Zoo
- [[LicenseLeaseChangedEventArgs]] — Arguments for OnLeaseChangedDelegate
- [[LicenseStatus]] — LicenseStatus class.
- [[LicenseType]] — LicenseType enumeration.
- [[LicenseUtils]] — License Manager Utilities.
- [[LoadPlugInResult]] — Result of attempting to load a plug-in
- [[LoadReturnCode]] — Rhino plug-in loading return codes.
- [[PlugIn]] — A general purpose utility plug-in that can contain one or more commands.
- [[PlugIn.UnknownUserDataEventArgs]] — Event argument passed to the <b>Rhino.PlugIns.PlugIn.UnknownUserData</b> event.
- [[PlugInDescriptionAttribute]] — Rhino plug-in developer information attributes.
- [[PlugInInfo]] — Contains detailed information about a Rhino plug-in.
- [[PlugInLoadTime]] — Rhino plug-in load time enumeration.
- [[PlugInType]] — Rhino plug-in type enumeration.
- [[PreviewNotification]]
- [[RenderPlugIn]] — A Rhino rendering plugin; applies materials, textures, and lights to a scene to produce rendered images.
- [[RenderPlugIn.PreviewRenderTypes]]
- [[RenderPlugIn.RenderFeature]]
- [[ValidateResult]] — ValidateProductKeyDelegate result code.
- [[WriteFileResult]]
- [[SaveFileHandler]] — Called when a user chooses to save a rendered scene as this custom file type.
- [[ValidateProductKeyDelegate]] — Validates a product key or license.
- [[VerifyLicenseKeyDelegate]] — Called by Rhino to verify a license key. For details, see http://developer.rhino3d.com/guides/rhinocommon/rhinocommon-zo
- [[OnLeaseChangedDelegate]] — Called by Rhino to signal that a lease from Rhino Accounts has changed. If LicenseLeaseChangedEventArgs.Lease is null, t
- [[VerifyPreviousVersionLicenseDelegate]] — Called by GetLicense/AskUserForLicense to verify that a previous version license.

# Better Files 2.5.0

**Cosmos Dark** is now available for the Better Files React card and View All. Menus, dialogs, and upload notifications follow the same theme. Cosmos remains the default.

## Enable Cosmos Dark

In **Setup → Custom Metadata Types → File Related List Config → Manage Records**, edit **Default**, set **Theme** to **Cosmos Dark**, and save. This setting applies across the org. It leaves the rest of Lightning unchanged.

## Installation

Salesforce released managed package **2.5.0.1** as an upgrade from **2.4.0.1**. Existing orgs are not upgraded automatically. No new permissions are required.

- [Install in production](https://login.salesforce.com/packaging/installPackage.apexp?p0=04tQl000000URsPIAW)
- [Install in a sandbox](https://test.salesforce.com/packaging/installPackage.apexp?p0=04tQl000000URsPIAW)

Package version ID `04tQl000000URsPIAW`

If you use Better Files React, [verify the UI bundle after upgrading](https://github.com/jawills/better-files/blob/v2.5.0/README.md#react-installation-and-upgrades). If you're upgrading from a version before 2.2.0, see the [Salesforce theme upgrade notes](https://github.com/jawills/better-files/blob/v2.5.0/RELEASE_NOTES_2.2.0.md#upgrade-notes).

## Validation

The managed package passed full validation with 91% Apex coverage. All 80 Lightning Web Component tests and 27 React tests passed. Salesforce Code Analyzer reported no high or critical findings. Both npm audits found zero vulnerabilities. We checked contrast in the local demo with sample files. We haven't tested this release in a subscriber org.

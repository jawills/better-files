# Better Files 2.6.0

Admins can now limit who deletes files in Better Files while keeping preview and bulk download available. The new **Delete Behavior** setting applies to both the Lightning and React View All lists.

## Configure Delete Behavior

In **Setup → Custom Metadata Types → File Related List Config → Manage Records**, edit **Default** and choose a mode.

- **Standard** keeps the existing behavior. Salesforce checks permissions when a user submits a delete. This is the default for new installs and upgrades.
- **Owner Only** disables Delete for files the user doesn't own. Selecting even one such file disables bulk Delete. The rule applies to administrators too.
- **Disabled** hides individual and bulk Delete actions and blocks all deletion through Better Files.

Better Files checks the setting again in Apex before deleting any files. Owner Only uses the current file owner, who may differ from the original uploader. These settings leave Salesforce's native Files page and file preview permissions unchanged.

## Installation

Salesforce released managed package **2.6.0.1** as an upgrade from **2.5.0.1**. Existing orgs can upgrade using the links below. No new permission sets are required.

- [Install in production](https://login.salesforce.com/packaging/installPackage.apexp?p0=04tQl000000UUjpIAG)
- [Install in a sandbox](https://test.salesforce.com/packaging/installPackage.apexp?p0=04tQl000000UUjpIAG)

Package version ID `04tQl000000UUjpIAG`

Assign **Better Files** to all users of either component. For React, also assign **Better Files React** and [verify the UI bundle after upgrading](https://github.com/jawills/better-files/blob/v2.6.0/README.md#react-installation-and-upgrades).

## Validation

The managed package passed full Salesforce validation with 91% Apex coverage. All 81 Lightning Web Component tests and 29 React tests passed. Salesforce Code Analyzer reported no high or critical findings. Both production dependency audits were clean. The full audits flagged development dependencies. We haven't tested this release in a subscriber org.

# Better Files 2.4.0

Better Files now checks every ID before deleting files. If a selection includes a record that isn't a file, the entire request stops before anything is deleted.

Both related lists now look up the parent record's name using its Salesforce ID. The lookup respects the user's permissions, and user-mode queries skip the shared record cache.

## Installation

Salesforce released managed package **2.4.0.1** as an upgrade from **2.3.0.1**. Existing orgs are not upgraded automatically. This release requires no new permission sets or theme settings.

- [Install in production](https://login.salesforce.com/packaging/installPackage.apexp?p0=04tQl000000URijIAG)
- [Install in a sandbox](https://test.salesforce.com/packaging/installPackage.apexp?p0=04tQl000000URijIAG)

Package version ID `04tQl000000URijIAG`

If you use Better Files React, [verify the UI bundle after upgrading](https://github.com/jawills/better-files/blob/v2.4.0/README.md#react-installation-and-upgrades). If you're upgrading from a version before 2.2.0, see the [Salesforce theme upgrade notes](https://github.com/jawills/better-files/blob/v2.4.0/RELEASE_NOTES_2.2.0.md#upgrade-notes).

## Validation

The managed package passed full validation with 91% Apex coverage. All 80 Lightning Web Component tests and 27 React tests passed. The AppExchange security rules and Salesforce Graph Engine reported zero violations, and both npm audits found zero vulnerabilities. This release hasn't been manually tested in a subscriber org.

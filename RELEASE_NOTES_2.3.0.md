# Better Files 2.3.0

The **Better Files** and **Better Files React** components now share the new Better Files icon in Lightning App Builder. File icons on record pages, permissions, and upload behavior stay the same.

## Installation

Salesforce released managed package **2.3.0.1** as an upgrade from **2.2.0.1**. Existing orgs are not upgraded automatically.

- [Install in production](https://login.salesforce.com/packaging/installPackage.apexp?p0=04tQl000000UQ8LIAW)
- [Install in a sandbox](https://test.salesforce.com/packaging/installPackage.apexp?p0=04tQl000000UQ8LIAW)

Package version ID `04tQl000000UQ8LIAW`

If you're upgrading from a version before 2.2.0, see the [Salesforce theme upgrade notes](https://github.com/jawills/better-files/blob/v2.3.0/RELEASE_NOTES_2.2.0.md#upgrade-notes).

## Validation

All 27 React tests and 80 Lightning Web Component tests passed. Both builds passed TypeScript checks. Salesforce Code Analyzer reported no high or critical findings. The managed package passed full validation with 91% Apex coverage. This release hasn't been manually tested in a subscriber org.

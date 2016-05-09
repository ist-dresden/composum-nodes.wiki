# Packages

The Package Manager is a Composum Console Module which provides a user interface for the Jackrabbit Vault Bundle which handles Content Packages.
The Jackrabbit Vault Bundle must be installed and active to use the Composum Package Manager console,
if the Vault bundle is not available the Package Manager is not visible in the Composum Console Main Menu.

## Package Browser

The first view displays the available packages arranged on the left side as a tree according to the package groups
(the API doesn't know a group hierarchy but it's possible the to arrange the packages similar to the nodes browser).
The view is structured as known from the Browser view. On the right side a query panel is visible on top and below the details panel.

![Package Manager](https://github.com/ist-dresden/composum/wiki/pckgmgr/images/package-manager.png)

The details view contains a list of packages if a group is selected in the tree;
if a package is selected then the package status with all package actions and two additional 'tabs'
\- the filter manipulation view and the coverage view - is shown.

### Actions

* edit the basic package properties
* download the package ZIP file


* install / reinstall the package
* build / rebuild the package ZIP file from current content
* uninstall the package by reinstalling the snapshot of the last 'install'
* delete the package (no implicit unistall before)


* add / create a new package
* upload a package


* refresh the curretn view

## Package Definition

## Package Deployment

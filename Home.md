# _Composum_

An Apache Sling Application Platform (asap) project.

### What is this repository for?

* a collection of useful tools for the Apache Sling framework

Starting with the Core Console...

## _Composum Core Console_

The Composum Core Console consist of a set of useful administration and development tools for the Sling Framework.

### JCR Browser.

The _Composum Browser_ gives you the ability to explore your Sling repository

![Sling/JCR browser view](https://github.com/ist-dresden/composum/wiki/browser/images/browser-props.png)

with a lot of [useful features](./Browser-Features):

* repository tree with configurable filters
* node creation / deletion / move / reorder
* property manipulation
* binary data upload / download
* component rendering and asset view
* template based queries with history
* JSON view, download and upload
* ACL view and manipulation
* Groovy script execution

see also: [Browser Features](./Browser-Features)

### Package Manager

To export and import collections of content nodes the [Apache Jackrabbit FileVault](https://jackrabbit.apache.org/filevault/) extension is very useful.

The _Composum Package Manger_ adds a user interface to the Jackrabbit Vault and makes is easy to manage Vault packages.

![Package Manager](https://github.com/ist-dresden/composum/wiki/pckgmgr/images/package-manager.png)

see also: [Package Manager](./Package-Manager)

### How do I get set up?

#### Download or build all Core modules (OSGi bundles)

1. Composum Core Sling API (com.composum.core.commons)
1. Composum Core Javascript Libraries (com.composum.core.jslibs)
1. Composum Core Console (com.composum.core.console)
1. Composum Core Package Manager (com.composum.core.pckgmgr)
1. Composum Core User Management (com.composum.core.usermgnt)

the latest release is [Release 1.5.3](https://github.com/ist-dresden/composum/releases/tag/release-1.5.3)

#### Configuration

no configuration

#### Dependencies

1. Sling Launchpad 7, 8, 9; Adobe AEM 5.6, 6.0, 6.1, 6.2
1. 3rd party libraries accessible as OSGi bundles (probably always present)
   - Apache Commons Lang 3
1. Java 1.7

#### Deployment instructions

Install all bundles using the OSGi Web Console or by the HTTP-API.
No further installation steps necessary.

Start it with a simple '/bin/browser.html' on your Apache Sling based system.
# Composum - Core #

An Apache Sling Application Platform (asap) project.

### What is this repository for? ###

* a collection of useful tools for the Apache Sling framework

Starting with a 'Slingified' JCR browser.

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

see also: [Features Overview](./Browser-Features)

### How do I get set up? ###

#### Download or build all Core modules (OSGi bundles) ####

0. Composum Core Sling AP (com.composum.core.commons)
* Composum Core Javascript Libraries (com.composum.core.jslibs)
* Composum Core Console (com.composum.core.console)

the latest release is [Release 1.32](https://github.com/ist-dresden/composum/releases/tag/release-1.3.0)

#### Configuration ####

no configuration

#### Dependencies ####

0. Sling Launchpad 7, Adobe AEM 5.6, 6.0 (works fine) 
  - Adobe AEM 6.1 is currently not recommended (there is some trouble with the Repository)
* 3rd party libraries accessible as OSGi bundles (probably always present)
  - Apache Commons Lang 3
* Java 1.7

#### Deployment instructions ####

Install all bundles using the OSGi Web Console or by the HTTP-API.
No further installation steps necessary.

Start it with a simple '/bin/browser.html' on your Apache Sling based system.
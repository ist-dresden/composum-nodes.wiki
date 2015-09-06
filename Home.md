# Composum - Core #

The Apache Sling Application Platform (asap)

### What is this repository for? ###

* sling/core modules - a raw JCR modification application (JCR Browser)
* browser link: /bin/browser.html

### How do I get set up? ###

#### Download or build all Core modules (OSGi bundles) ####

0. Composum Core Sling AP (com.composum.core.commons)
* Composum Browser Javascript Libraries (com.composum.core.jslibs)
* Composum Core Browser Utility (com.composum.core.console)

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
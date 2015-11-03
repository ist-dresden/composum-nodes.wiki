## Favorites <sup>(new)</sup>

Working in the Repository you often switch between different nodes. To make this easier the 'features' feature is now available. You can mark resources as favorites and toggle between the tree view and the favorites view in the left navigation area. 

![Favorites](https://github.com/ist-dresden/composum/wiki/images/features/favorites.png)

The favorites view lists all marked favorites sorted by their path on the views top area. The bottom area lists the last 20 resources selected recently. This list is filled automatically.

## Script Runner <sup>(new)</sup>

Selecting a node which is a Groovy script file an additional feature is available in the text view of such a node. This Groovy Runner feature enables the execution of the selected script on the repositories server. The script implementation provides some useful variables to access the repository such as the session, a resource recover, the bundle context and much more, but you can configure your own script setup in the OSGi configuration.

![Script Runner](https://github.com/ist-dresden/composum/wiki/images/features/groovyrunner.png)

The favorites view lists all marked favorites sorted by their path on the views top area. The bottom area lists the last 20 resources selected recently. This list is filled automatically.

## Filters

The resource tree uses filters to define the current scope of interest of the resource content. The 'default' filter for example hides all special content nodes of the repository such as ACLs or node types. If you want to see all resources/nodes the the 'unfiltered' filter configuration is the right choice.

Some filters are preconfigured and used by the Composum Console Browser implementation for special purposes such as the selection of node reference targets (needs 'referenceable' nodes) with the preconfigured 'referenceable' filter.

All Filter configurations can be modified or extended in the OSGi configuration (Composum Core Configuration). You can add your own filters or modify the preconfigured filters. A filter is declared by a string in a kind of an RPN using short names of the filter implementation classes and regular expressions to describe the filter rules, for example - the 'Page' filter:

`or{ResourceType(+'^[a-z]+:.*[Pp]age$'),and{PrimaryType(+'^nt:file$'),MimeType(+'^text/html$')}}`

selects all resources which name ends as 'page' and starts with a namespace or file resources with the HTML mime type.

You can select your filter in the tree actions toolbar on the bottom of the tree. The selected filter is also used to filter out the query results unless this filter usage is switched off in the query panel.

![Filters](https://github.com/ist-dresden/composum/wiki/images/features/filters.png)
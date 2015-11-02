## Filters

The resource tree uses preconfigured filters to define a scope of the resource content. The 'default' filter for example hides all special content nodes of the repository such as ACLs or node types. If you want to see all resources/nodes the the 'unfiltered' filter configuration is the right choice.

Some filters are preconfigured and used by the Composum Console Browser for special purposes such as the selection of node reference targets (needs 'referenceable' nodes) on which is used the preconfigured 'referenceable' filter.

All Filter configurations can be modified or extended in the OSGi configuration. You can add your own filters or modify the preconfigured filters. A filter is declared by a string in a kind of an RPN using short names of the filter implementation classes, for example: 
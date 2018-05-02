# Load Order with Reference xpath and xml files

A listing of named xpaths for the firewall are contained in the repo as xpaths_list.py:
[Xpaths List](https://github.com/PaloAltoNetworks/iron-skillet/blob/master/PANOS_version-08.0/xml-config-snippets/xpaths_list.py)

This is a python dictionary that can be used within scripts. The key is the reference name for the xpath and the value is the xpath name. The key and value will be referenced in the table below to show load order. Load order is critical since some configuration elements like security rules rely on predefined objects such as EDLs, logging profiles, and security profiles.

A python Ordered Dictionary is used to show the config load order. The key is the xpath name and the value is the config snippet file name.

[Snippet Load Order](https://github.com/PaloAltoNetworks/iron-skillet/blob/master/PANOS_version-08.0/xml-config-snippets/snippet_load_order.py)

[Config Snippets Folder](https://github.com/PaloAltoNetworks/iron-skillet/tree/master/PANOS_version-08.0/xml-config-snippets)
       

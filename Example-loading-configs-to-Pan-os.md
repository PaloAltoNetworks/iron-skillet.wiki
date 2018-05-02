# Load Order with Reference xpath and xml files

[Xpaths List](https://github.com/PaloAltoNetworks/iron-skillet/blob/master/PANOS_version-08.0/xml-config-snippets/xpaths_list.py)

[Config Snippets Folder](https://github.com/PaloAltoNetworks/iron-skillet/tree/master/PANOS_version-08.0/xml-config-snippets)

[Snippet Load Order](https://github.com/PaloAltoNetworks/iron-skillet/blob/master/PANOS_version-08.0/xml-config-snippets/snippet_load_order.py)


The xpaths list is a python dictionary that can be used within scripts. The key is the reference name for the xpath and the value is the xpath name. The key and value will be referenced in the table below to show load order. 

A python Ordered Dictionary is used to show the config load order. The key is the xpath name and the value is the config snippet file name.Load order is critical since some configuration elements like security rules rely on predefined objects such as EDLs, logging profiles, and security profiles.

With the xpath, snippet, and load order various tools can be used to add configuration using the API.

## Using CURL to configure the device

The API is based on simple http calls with associated data. The foundation of the url is **'https://{{ IP address }}/api**

Curl allows for a command line wrapper to make the http call. The syntax looks like:

_curl_ -k -d 'type=config&action=set&xpath=**{{ xpath }}**&key={{ api-key }}' 'https://192.168.55.5/api/'


       
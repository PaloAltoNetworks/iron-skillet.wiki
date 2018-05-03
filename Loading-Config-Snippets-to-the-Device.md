The repo contains recommended xml snippets in their raw form to be loaded to the device. Below are ways to load these configurations using simple api calls.

## Reference values contained in the repo

| Panorama | Pan-OS |
| --- | --- |
| [xpaths list](https://github.com/PaloAltoNetworks/iron-skillet/blob/master/Panorama_version-08.0/xml-config-snippets/xpaths_list.py) | [xpaths list](https://github.com/PaloAltoNetworks/iron-skillet/blob/master/PANOS_version-08.0/xml-config-snippets/xpaths_list.py) |
| [config snippets folder](https://github.com/PaloAltoNetworks/iron-skillet/tree/master/Panorama_version-08.0/xml-config-snippets) | [config snippets folder](https://github.com/PaloAltoNetworks/iron-skillet/tree/master/PANOS_version-08.0/xml-config-snippets) |
| [snippet load order](https://github.com/PaloAltoNetworks/iron-skillet/blob/master/Panorama_version-08.0/xml-config-snippets/snippet_load_order.py) | [snippet load order](https://github.com/PaloAltoNetworks/iron-skillet/blob/master/PANOS_version-08.0/xml-config-snippets/snippet_load_order.py) |



* **xpaths list:** a python dictionary that can be used within scripts. The key is the reference name for the xpath and the value is the xpath name. The key and value will be referenced in the table below to show load order. 

* **config snippets folder:** set of xml files named according to config element; referenced as the value in the snippet load order dictionary

* **snippet load order:** A python Ordered Dictionary used to show the config load order. The key is the xpath name from the xpaths list and the value is the config snippet file name. Load order is critical since some configuration elements like security rules rely on predefined objects such as EDLs, logging profiles, and security profiles.

With the xpath, snippet, and load order various tools can be used to add configuration using the API.

## Using pan-python to load snippets from a unix/linux shell

### pan-python install and basic training

Pan-python provides a simple command-line model to use the API. The same xpath-snippet model is used to add configuration elements.

[pan-python repo](https://github.com/kevinsteves/pan-python)

Training for pan-python including the initial install into a venv and getting the api key are found here:

[pan-python api lab](http://api-lab.paloaltonetworks.com)


### pan-python full syntax for loading a config element

_**{{ ip address }}**_ is the device ip address

_**{{ api-key }}**_ is the user/device specific api key

_**{{ filename }}**_ is the xml snippet to be loaded

_**{{ xpath }}**_ is the xpath specific to the config element


_panxapi.py_ -h _**{{ ip address }}**_ -K _**{{ api-key }}**_ -S _**{{ filename.xml }}**_ "_**{{ xpath }}**_"

For example, to load the tag.xml file to ip address 192.168.55.10 and api-key: 12345 would be:

_panxapi.py_ -h 192.168.55.10 -K 12345 -S tag.xml "/config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/tag"

or an external list (aka EDL):

_panxapi.py_ -h 192.168.55.10 -K 12345 -S external_list.xml "/config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/external-list"

NOTE: Based on your pan-python install and use of .panrc you may not require the -h and -K elements and only have to reference the xpath and filename.
 
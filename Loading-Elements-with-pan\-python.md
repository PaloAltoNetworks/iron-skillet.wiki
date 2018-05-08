# pan-python install and basic training

Pan-python provides a simple command-line model to use the API. The same xpath-snippet model is used to add configuration elements.

[pan-python repo](https://github.com/kevinsteves/pan-python)

Training for pan-python including the initial install into a venv and getting the api key are found here:

[pan-python api lab](http://api-lab.paloaltonetworks.com)


## pan-python full syntax for loading a config element

_**{{ ip address }}**_ is the device ip address

_**{{ api-key }}**_ is the user/device specific api key

_**{{ filename }}**_ is the xml snippet to be loaded

_**{{ xpath }}**_ is the xpath specific to the config element


```
panxapi.py -h _**{{ ip address }}**_ -K _**{{ api-key }}**_ -S _**{{ filename.xml }}**_ "_**{{ xpath }}**_"
```

For example, to load the tag.xml file to ip address 192.168.55.10 and api-key: 12345 would be:

```
panxapi.py -h 192.168.55.10 -K 12345 -S tag.xml "/config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/tag"
```

or an external list (aka EDL):

```
panxapi.py -h 192.168.55.10 -K 12345 -S external_list.xml "/config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/external-list"
```

NOTE: Based on your pan-python install and use of .panrc you may not require the -h and -K elements and only have to reference the xpath and filename.
 
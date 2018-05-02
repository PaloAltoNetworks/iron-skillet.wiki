# The Palo Alto Networks Panorama/PANOS API - XML

For extended reading about the API, you can access the documentation for 8.1 here:

[pan-os 8.1 API Reference](https://www.paloaltonetworks.com/documentation/81/pan-os/xml-api)

The configuration file and api calls are XML specific. XML is based on XML nodes with the xpath specifying the node in the tree to be referenced. Thus in order to use the API 2 configuration items are needed:

1. The xpath pointing to the node to be configured
2. The xml snippet to be used in the configuration

Along with these two items, the IP address of the device and a user-based API are required to modify the configuration.

All configuration examples in the wiki will use action=set.
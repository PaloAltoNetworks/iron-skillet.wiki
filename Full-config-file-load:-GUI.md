## Full config load Overview

Similar to a device bootstrap, a full xml can be loaded into the system as a candidate configuration. This provides the simplicity of loading a new configuration but will replace any configuration currently in the device.

In comparison, a load config partial requires additional steps but merges into the existing configuration instead of replacing.

The steps below can be used for a full configuration load and replace.

## Edit the configuration xml file

Since this will replace the existing configuration, the user is required to modify the xml file with admin accounts, management IP, and other initial configuration values. 

The template uses {{ text }} markers in the config file to denote values that MUST be changed. During a commit, the device will show an error with the {{ text }} values in the error message.

## Importing the Day One configuration into the firewall using the GUI

1. Log into the firewall and click on the _**Device**_ tab

2. Select _**Setup**_ in the left nav bar

3. Click on the _**Operations**_ tab

_**NOTE:**_ You can perform a _**Save named configuration snapshot**_ as backup prior to loading the new configuration

4. Then _**Import the Name Configuration File**_ choosing the day one config xml file


## Loading the configuration elements from the PAN-OS command line

1. Log into the PAN-OS command line

2. Enter configure to go into configuration mode

3. Paste in each of the _**load config partial**_ commands, in order

4. Once complete use the GUI to verify the configuration elements have been loaded then _**commit**_


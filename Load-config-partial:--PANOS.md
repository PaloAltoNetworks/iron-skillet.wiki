# Using load config partial

The configuration file uses the xml format. Therefore each configuration element sits in the xml tree and is referenced by its _**xpath**_.

Using this concept, a template configuration file can be imported into Panorama or the firewall with only the referenced elements merged into the existing configuration. This is more modular than loading a full configuration file that replaces the existing configuration.

The syntax used for loading the templates is:

```
load config partial from {{filename}} from-xpath {{xpath}} to-xpath {{xpath}} mode merge
```

where {{filename}} is the xml file loaded into the device and {{xpath}} denote what part of the configuration is being merged.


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


## Load config partial commands

Cut-and-paste from the table below into the PAN-OS command line while in configuration mode.

You can paste multiple items. The system will pause during each load config partial, return a status message, then move to the next load. When complete, ensure the final load is entered and a status message received.

| Command line items | 
| --- | 
|load config partial from firewall_day_one_0.91.xml from-xpath /config/shared/log-settings to-xpath /config/shared/log-settings mode merge|
|load config partial from firewall_day_one_0.91.xml from-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/tag to-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/tag mode merge|
| load config partial from firewall_day_one_0.91.xml from-xpath /config/devices/entry[@name='localhost.localdomain']/deviceconfig/system to-xpath /config/devices/entry[@name='localhost.localdomain']/deviceconfig/system mode merge |
| load config partial from firewall_day_one_0.91.xml from-xpath /config/devices/entry[@name='localhost.localdomain']/deviceconfig/setting to-xpath /config/devices/entry[@name='localhost.localdomain']/deviceconfig/setting mode merge |
| load config partial from firewall_day_one_0.91.xml from-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/address to-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/address mode merge |
| load config partial from firewall_day_one_0.91.xml from-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/external-list to-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/external-list mode merge |
| load config partial from firewall_day_one_0.91.xml from-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/profiles to-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/profiles mode merge |
| load config partial from firewall_day_one_0.91.xml from-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/profile-group to-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/profile-group mode merge |
| load config partial from firewall_day_one_0.91.xml from-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/rulebase to-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/rulebase mode merge |
| load config partial from firewall_day_one_0.91.xml from-xpath /config/devices/entry[@name='localhost.localdomain']/network/profiles/zone-protection-profile to-xpath /config/devices/entry[@name='localhost.localdomain']/network/profiles/zone-protection-profile mode merge |
| load config partial from firewall_day_one_0.91.xml from-xpath /config/shared/reports to-xpath /config/shared/reports mode merge |
| load config partial from firewall_day_one_0.91.xml from-xpath /config/shared/report-group to-xpath /config/shared/report-group mode merge |
| load config partial from firewall_day_one_0.91.xml from-xpath /config/shared/email-scheduler to-xpath /config/shared/email-scheduler mode merge|
| |

## Configuration Elements Load Order Explained
Each xpath in the load config partial gives an indication of each element loaded. Below is a simple explanation of the configuration elements.




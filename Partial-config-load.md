placeholder


| Element | load config partial CLI |
| --- | --- |
| shared log settings | load config partial from firewall_day_one_0.91.xml from-xpath /config/shared/log-settings to-xpath /config/shared/log-settings mode merge |
| tag | load config partial from firewall_day_one_0.91.xml from-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/tag to-xpath /config/devices/entry[@name='localhost.localdomain']/vsys/entry[@name='vsys1']/tag mode merge |
| [snippet load order](https://github.com/PaloAltoNetworks/iron-skillet/blob/master/docs/panorama_snippet_load_order.py) | [snippet load order](https://github.com/PaloAltoNetworks/iron-skillet/blob/master/docs/panorama_snippet_load_order.py) |

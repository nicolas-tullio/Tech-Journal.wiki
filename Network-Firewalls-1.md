## Updating VyOS
VyOS documentation for updating VyOS here: [https://docs.vyos.io](https://docs.vyos.io/en/latest/installation/update.html)

## Configuring RIP
* set protocols rip interface [INTERFACE]
* set protocols rip network [NETWORK ID/MASK]

## Firewall Zones creation
Create and link firewall zones to interfaces

* set zone-policy zone `zone name` interface `interface`

Create firewalls for links, with a default drop

* set firewall name `fw name` default-action drop

Enable logging

* set firewall name `fw name` enable-default-log

Assign firewall to zone

* set zone-policy zone `interface` from `interface` firewall name `fw name`

To monitor firewall logs: `tail -f /var/log/messages | grep _interface_`
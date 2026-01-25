#VYOS
- Our firewall uses vyos, which is a fully functional but console based network appliance and it is a favorite among networking and security professionals

- We centered mainly around the commands configure, commit, and save. **configure** mode allows for changes to be made to the running configuration. **commit** applies these changed to the running configuration, but the changed persist after reload only if **save** is used as well

|Other Commands||
|-|-|
|show interfaces|showed the interfaces that were on my fw vm|
|set/delete interfaces ethernet eth(x) address [IPADDRESS/NETMASK]|Either adding or removing an address to a specific interface|
|set/delete interfaces ethernet eth(x) description [x]|sets the description|

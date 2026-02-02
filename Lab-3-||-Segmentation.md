# Full VyOS setup
|Desc|Command|
|-|-|
|Setting Hostname|set system host-name fw1-yourname|
|Setting interface ethx description |set interfaces ethernet eth0 description something|
|Setting interface ethx address|set interfaces ethernet eth0 address IPADDRESS/MASK|
|Setting gateway next-hop|set protocols static route 0.0.0.0/0 next-hop GATEWAYADDRESS|
|Setting name server|set system name-server NAMESERVERADDRESS|
|Setting dns forwarding service (where its going)|set service dns forwarding listen-address LISTENINGADDRESS|
|Setting dns forwarding service (where its coming from)|set service dns forwarding allow-from IPNETWORKADDRESS/MASK|
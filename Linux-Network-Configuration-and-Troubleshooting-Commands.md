$ifconfig

$ifconfig eth0

## Assigning an IP and gateway
$ ifconfig eth0 192.168.50.5 netmask 255.255.255.0


## Enable eth0
$ ifup eth0
## Disable eth0
# ifdown eth0
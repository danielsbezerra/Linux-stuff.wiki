$ifconfig

$ifconfig eth0

## Assigning an IP and gateway
$ ifconfig eth0 <ip> netmask 255.255.255.0

## Enable eth0
$ ifup eth0
## Disable eth0
$ ifdown eth0

## Tracerout
Traceroute is a network troubleshooting utility which shows number of hops taken to reach destination also determine packets traveling path.

$ traceroute <ip>
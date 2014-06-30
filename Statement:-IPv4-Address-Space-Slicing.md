I hereby state that I have chosen to:

= Claim the following subnets for use in the nascent web application cluster:
    - 192.168.16.0/20
Address:   192.168.16.1          11000000.10101000.0001 0000.00000001
Netmask:   255.255.240.0 = 20    11111111.11111111.1111 0000.00000000
Wildcard:  0.0.15.255            00000000.00000000.0000 1111.11111111
=>
Network:   192.168.16.0/20       11000000.10101000.0001 0000.00000000 (Class C)
Broadcast: 192.168.31.255        11000000.10101000.0001 1111.11111111
HostMin:   192.168.16.1          11000000.10101000.0001 0000.00000001
HostMax:   192.168.31.254        11000000.10101000.0001 1111.11111110
Hosts/Net: 4094                  (Private Internet)

= Slice it up in /24 parts in the following fashion:
    - 4 most significant bits will be used as a subnet identifier,
    - 8 least significant bits will be used as a host identifier,

= Slice every /24 subnet in the following fashion:
    - addresses of form 00xxxxxx (there's 63 of such, not counting all 0 as a subnet identifier) will be reserved for infrastructure hosts,
    - addresses of form 01xxxxxx (there's 64 of such) will be reserved for automatic dhcp allocation,
    - addresses of form 1xxxxxxx (there's 127 of such, not counting the broadcast address 11111111) will be reserved for future use.

Thus we will have reserved 1024 addresses for automatic dhcp allocation, on 16 (presumably non-commutable) subnets.

= The stated choices are intended to be used as follows:
    - On every physical host there will be a virtual bridge and a commutation domain
    - On every physical host there will be a DHCP server that will have been automatically allocating an IP address to every virtual machine joining its virtual bridge.
    - Every physical host's network will be connected to the others via IP-level routing.


= The other choice would be to assign single homogeneous network to all the set of virtual machine pools and ensure Ethernet-level commutativity. Pros and cons of each are not yet clear to me. Of course we could always just join our /24 subnets in a single commutation domain with no apparent consequence.
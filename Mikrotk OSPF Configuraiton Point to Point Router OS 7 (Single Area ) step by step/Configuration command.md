
MIKROTIK  OSPF Configuration Single AREA  Router OS 7
################Router 1 Configuration###########
[admin@R1] > export 
# 2026-12-11 11:35:50 by RouterOS 7.24.7
# system id = Z84FDr3cORL
#
/interface bridge
add name=loopback
/interface ethernet
set [ find default-name=ether1 ] disable-running-check=no
set [ find default-name=ether2 ] disable-running-check=no
set [ find default-name=ether3 ] disable-running-check=no
set [ find default-name=ether4 ] disable-running-check=no
/routing ospf instance
add disabled=no name=ospf-instance-1 router-id=1.1.1.1
/routing ospf area
add disabled=no instance=ospf-instance-1 name=ospf-area-0
/ip address
add address=1.1.1.1 interface=loopback network=1.1.1.1
add address=172.30.10.1/30 interface=ether1 network=172.30.10.0
add address=192.168.10.1/24 interface=ether3 network=192.168.10.0
add address=192.168.20.1/24 interface=ether4 network=192.168.20.0
/ip dhcp-client
add interface=ether1 name=client1
/routing ospf interface-template
add area=ospf-area-0 auth=md5 disabled=no networks=172.30.10.0/30,1.1.1.1/32
add area=ospf-area-0 disabled=no networks=192.168.10.0/24
add area=ospf-area-0 disabled=no networks=192.168.20.0/24
/system identity
set name=R1


################Router 2 Configuration###########
[admin@R2] > export 
# 2026-12-11 11:36:51 by RouterOS 7.24.7
# system id = lheNqhp4BnK
#
/interface bridge
add name=loopback
/interface ethernet
set [ find default-name=ether1 ] disable-running-check=no name=ether5
set [ find default-name=ether2 ] disable-running-check=no name=ether6
set [ find default-name=ether3 ] disable-running-check=no name=ether7
set [ find default-name=ether4 ] disable-running-check=no name=ether8
/routing ospf instance
add disabled=no name=ospf-instance-1 router-id=2.2.2.2
/routing ospf area
add disabled=no instance=ospf-instance-1 name=ospf-area-0
/ip address
add address=2.2.2.2 interface=loopback network=2.2.2.2
add address=172.30.10.2/30 interface=ether5 network=172.30.10.0
add address=192.168.30.1/24 interface=ether6 network=192.168.30.0
add address=192.168.40.1/24 interface=ether8 network=192.168.40.0
/ip dhcp-client
# Interface not active
add interface=*2 name=client1
/routing ospf interface-template
add area=ospf-area-0 auth=md5 disabled=no networks=172.30.10.0/30,2.2.2.2/32
add area=ospf-area-0 disabled=no networks=192.168.30.0/24
add area=ospf-area-0 disabled=no networks=192.168.60.0/24
/system identity
set name=R2

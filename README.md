# mplstrace

Simple containerlab topology to demonstrate how traceroute works in an L3VPN across an MPLS core.

Arista cEOS devies are used for core PE and P routers, and generic Linux containers based on Debain running FRR are used for CEs.

The key elements at play here are:

* Underlay loopback is used to source ICMP packets on P routers
  * Even though these IPs are not part of the BLUE or RED VRF
* ICMP Tunneling is used by P routers to forward TTL exceeded messages 
  * In other words they are forwarded over the LSP they arrived on to the egress PE
  * The egress PE then forwards them back along the same path to the source
  * This is what leads to confusing RTT measurements on intermediate nodes across MPLS networks

## Topology

The network is laid out as follows:

[![mplstrace lab topology](diagram/mpls_trace_lab.png)](diagram/mpls_trace_lab.pdf?raw=true)

ISIS is used with Segment Routing extensions to signal MPLS LSPs.  IBGP is configured in a full mesh between all the PEs, using VPNv4 SAFI.  Customer VRFs "BLUE" and "RED" are configured on the PEs and exported in this address fam.  Link addressing between PE<->CE is also exported into BGP for each VRF.  CEs and PEs exchange routes using unicast EBGP, each CE announces one loopback address.

## Trace

On "BLUE CE1" we learn all the VRF routes from PE1 over EBGP, specifically the link addressing and loopbacks of all the remote CEs:
```
root@ce1:~# ip route show proto bgp 
198.51.100.22/31 nhid 17 via 198.51.100.20 dev eth1 metric 20 
198.51.100.24/31 nhid 17 via 198.51.100.20 dev eth1 metric 20 
203.0.113.22 nhid 17 via 198.51.100.20 dev eth1 metric 20 
203.0.113.23 nhid 17 via 198.51.100.20 dev eth1 metric 20 
```

But we see the P router link IPs in a trace:
```
root@ce1:~# traceroute -e -I -n -w 1 198.51.100.25 
traceroute to 198.51.100.25 (198.51.100.25), 30 hops max, 60 byte packets
 1  198.51.100.20  0.445 ms  0.012 ms  0.007 ms
 2  198.51.100.193 <MPLS:L=900003,E=0,S=0,T=1/L=100000,E=0,S=1,T=1>  5.684 ms  6.708 ms  6.865 ms
 3  198.51.100.195 <MPLS:L=900003,E=0,S=0,T=1/L=100000,E=0,S=1,T=2>  4.379 ms  6.076 ms  6.135 ms
 4  198.51.100.199 <MPLS:L=900003,E=0,S=0,T=1/L=100000,E=0,S=1,T=3>  7.152 ms  7.585 ms  8.041 ms
 5  198.51.100.203 <MPLS:L=900003,E=0,S=0,T=1/L=100000,E=0,S=1,T=4>  9.538 ms  9.742 ms  10.313 ms
 6  198.51.100.209 <MPLS:L=100000,E=0,S=1,T=1>  8.149 ms  8.925 ms  9.006 ms
 7  198.51.100.25  10.236 ms  5.963 ms  5.190 ms
```

Even if we try to route these loopback addresses to the PE we still cannot reach them:
```
root@ce1:~# ip route add 198.51.100.193/32 via 198.51.100.20     # (P1 IP on link to PE1)

root@ce1:~# ip route get fibmatch 198.51.100.193
198.51.100.193 via 198.51.100.20 dev eth1 

root@ce1:~# ping -c 2 198.51.100.193
PING 198.51.100.193 (198.51.100.193) 56(84) bytes of data.
From 198.51.100.20 icmp_seq=1 Destination Net Unreachable
From 198.51.100.20 icmp_seq=2 Destination Net Unreachable
```

198.51.100.192/31 is actually configured on PE1, but it is in the global table not the VRF.  So when PE1 gets these pings on a VRF-bound interface it has no route to the destination, and returns unreachables.

## Conclusion

Traces work good to see what hops we took.  They do not reflect accurate RTT, and they will break if we enable uRPF on the PE facing CE interfaces.

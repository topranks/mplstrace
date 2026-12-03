# mplstrace

Simple containerlab topology to demonstrate how traceroute works in an L3VPN across an MPLS core.

Arista cEOS devies are used for core PE and P routers, and generic Linux containers based on Debain running FRR are used for CEs.

The key elements at play here are:

* Global table/underlay link addressing is used to source ICMP packets on P routers
  * Even though these IPs are not part of the BLUE or RED VRF
* `mpls icmp ttl-exceeded tunneling` is enabled on P routers to forward TTL exceeded messages
  * i.e. they get forwarded by the P over the LSP they arrived on, all the way to the egress PE
  * The egress PE then forwards them back along the same path to the source
  * This is what leads to confusing RTT measurements on intermediate nodes across MPLS networks

## Topology

The network is laid out as follows:

[![mplstrace lab topology](diagram/mpls_trace_lab.png)](diagram/mpls_trace_lab.pdf?raw=true)

Summary:

* ISIS is used with Segment Routing extensions to signal MPLS LSPs
* IBGP is configured in a full mesh between all the PEs, using VPNv4 SAFI
* Customer VRFs "BLUE" and "RED" are configured on the PEs and exported in VPNv4
* Link addressing between PE<->CE is also exported into BGP for each VRF
* CEs and PEs exchange routes using unicast EBGP, each CE announces one loopback address

## Trace

### BLUE VRF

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
root@ce1:~# traceroute -e -I -n 198.51.100.25 
traceroute to 198.51.100.25 (198.51.100.25), 30 hops max, 60 byte packets
 1  198.51.100.20  0.077 ms  0.010 ms  0.013 ms
 2  198.51.100.193 <MPLS:L=900003,E=0,S=0,T=1/L=100001,E=0,S=1,T=1>  5.746 ms  7.179 ms  7.568 ms
 3  198.51.100.195 <MPLS:L=900003,E=0,S=0,T=1/L=100001,E=0,S=1,T=2>  5.186 ms  6.399 ms  6.722 ms
 4  198.51.100.199 <MPLS:L=900003,E=0,S=0,T=1/L=100001,E=0,S=1,T=3>  7.967 ms  9.049 ms  9.678 ms
 5  198.51.100.203 <MPLS:L=900003,E=0,S=0,T=1/L=100001,E=0,S=1,T=4>  9.714 ms  9.741 ms  10.368 ms
 6  198.51.100.209 <MPLS:L=100001,E=0,S=1,T=1>  10.388 ms  10.994 ms  11.097 ms
 7  198.51.100.25  10.347 ms  5.884 ms  6.097 ms
```

Even if we try to route these addresses to the PE we still cannot reach them:
```
root@ce1:~# ip route add 198.51.100.193/32 via 198.51.100.20     # (P1 IP on link to PE1)

root@ce1:~# ip route get fibmatch 198.51.100.193
198.51.100.193 via 198.51.100.20 dev eth1 

root@ce1:~# ping 198.51.100.193
PING 198.51.100.193 (198.51.100.193) 56(84) bytes of data.
From 198.51.100.20 icmp_seq=1 Destination Net Unreachable
From 198.51.100.20 icmp_seq=2 Destination Net Unreachable
```

198.51.100.192/31 is actually configured on PE1, but it is in the global table not the VRF.  So when PE1 gets these pings on a VRF-bound interface it has no route to the destination, and returns unreachables.

### RED VRF

RED VRF is something similar, it only has the CE link and loopback routes, which we learn on the CEs over EBGP:
```
root@opencode:~# ip route show proto bgp 
198.51.100.12/31 nhid 17 via 198.51.100.10 dev eth1 metric 20 
198.51.100.14/31 nhid 17 via 198.51.100.10 dev eth1 metric 20 
203.0.113.12 nhid 17 via 198.51.100.10 dev eth1 metric 20 
203.0.113.13 nhid 17 via 198.51.100.10 dev eth1 metric 20 
```
Traceroute works similar, we can see that the same LSP is used for instance between PE1 and PE3, so same outer MPLS label.  Only difference on the core hops is the inner/service label, representing the other VRF:
```
root@opencode:~# traceroute -e -I -n 198.51.100.15
traceroute to 198.51.100.15 (198.51.100.15), 30 hops max, 60 byte packets
 1  198.51.100.10  0.214 ms  0.010 ms  0.007 ms
 2  198.51.100.193 <MPLS:L=900003,E=0,S=0,T=1/L=100000,E=0,S=1,T=1>  5.208 ms  5.550 ms  6.270 ms
 3  198.51.100.195 <MPLS:L=900003,E=0,S=0,T=1/L=100000,E=0,S=1,T=2>  7.072 ms  8.304 ms  8.707 ms
 4  198.51.100.199 <MPLS:L=900003,E=0,S=0,T=1/L=100000,E=0,S=1,T=3>  8.668 ms  10.127 ms  11.077 ms
 5  198.51.100.203 <MPLS:L=900003,E=0,S=0,T=1/L=100000,E=0,S=1,T=4>  9.558 ms  10.147 ms  10.874 ms
 6  198.51.100.209 <MPLS:L=100000,E=0,S=1,T=1>  11.084 ms  11.085 ms  11.604 ms
 7  198.51.100.15  11.658 ms  6.935 ms  6.730 ms
```

## Conclusion

Traces work fine to see what hops we took, the main reason we want them.  They do not reflect accurate RTT, and they will break if we enable uRPF on the PE facing CE interfaces.

Though not tested, if we disabled ICMP tunneling we would not see any information returned in the trace for the intermediate hops, as the Ps have no route back to the source.  We could also disable decrementing the TTL of the IP packets themselves, in which case the trace would only show the ingress and egress PEs.

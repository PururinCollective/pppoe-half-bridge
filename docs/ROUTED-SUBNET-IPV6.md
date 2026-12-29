# Routed Subnet and IPv6 Prefix Delegation

This page shows how PPPoE Half-Bridge gives a routed IPv4 subnet of the ISP
and the delegated IPv6 prefix to one or more routers on the port, and how the
prefix is sliced: one part per downstream router, automatically.

## 1. Routed IPv4 Subnet

Some ISPs route a subnet to the PPPoE connection (a static block, for example
`203.0.113.8/29`) in addition to the PPPoE address. With
`option subnet '203.0.113.8/29'`:

* Every address of the subnet is given out as a /32, **network and broadcast
  address included**: a /32 has no network or broadcast address. A /29 gives
  8 addresses, not 6.
* The pool is the PPPoE address first, then the addresses of the subnet in
  order. The PPPoE address is not given twice when it is inside the subnet.
* Several routers share the port through a switch. Each router gets one
  address. Proxy ARP on the port answers for 198.51.100.1, the gateway.
* The first address a router (MAC address) receives stays its address
  (static lease) until `halfbridge clear` or a reboot: a router keeps its
  address over a PPPoE reconnect and a lease expiry.
* The table of the port routes the whole subnet to the port; the firewall
  accepts the subnet as a source (BCP 38).

Rules of the setting (both backends, and `halfbridge subnet`):

| Rule | Example |
|---|---|
| Prefix length 24-30 | `/31` and `/32` are refused |
| The address is the network address | `203.0.113.8/29` yes, `203.0.113.9/29` and `203.0.113.4/29` no |
| No overlap with the LAN of the ONT | `192.168.0.0/24` is refused when the ONT LAN is `192.168.0.1/24` |

A subnet that fails a rule is not used: the PPPoE address only, with the
reason in the log and in `halfbridge status`.

| Subnet | Addresses on the port (with the PPPoE address) |
|---|---|
| none | 1 |
| /30 | 5 |
| /29 | 9 |
| /28 | 17 |
| /24 | 257 (the C backend serves at most 300) |

## 2. IPv6 Prefix Delegation

The ISP delegates a prefix to the PPPoE connection (DHCPv6 IA_PD, received by
the stock client or by `odhcp6c`). PPPoE Half-Bridge gives it to the router(s)
by DHCPv6 prefix delegation, from the gateway `fe80::1`:

* Router advertisements from `fe80::1`: managed and other configuration flags,
  the MTU, the DNS servers (RDNSS), router lifetime 1800 s, 0 in the last one
  at a stop. The router takes `fe80::1` as its default gateway.
* Each delegated part is routed to the link-local address of its router, in
  the table of the port. The rest of the prefix is `unreachable` in that
  table, so traffic to a part no router has does not loop to the ISP.
* The lifetimes are the lease time, at most those of the ISP. A renewal of the
  ISP lease moves the ends of the lifetimes without a restart of the server
  (a restart would send the last advertisement and take the routes away).

## 3. Automatic Prefix Slicing

Without a routed subnet, one router is expected: it gets the **whole prefix**.
With a routed subnet, one router per address is expected, and the prefix is
cut into equal parts, **one part per address of the port**:

```
bits   = the smallest b with 2^b >= number of addresses, at most 4
part   = prefix length + bits, at most 64
parts  = 2^bits, at most 16
```

| Delegated | Routed subnet | Addresses | Part per router | Parts |
|---|---|---|---|---|
| /56 | none | 1 | /56 (whole) | 1 |
| /56 | /30 | 5 | /59 | 8 |
| /56 | /29 | 9 | /60 | 16 |
| /56 | /28 | 17 | /60 | 16 (the 17th router gets no prefix) |
| /48 | /29 | 9 | /52 | 16 |
| /60 | /29 | 9 | /64 | 16 |
| /62 | /29 | 9 | /64 | 4 (routers 5-9 get no prefix) |
| /64 | any | | /64 | 1 (the first router only) |

Each router (DUID) keeps the **number of its part** (static lease, the pin
file): when the ISP delegates a new prefix, every router gets the part at the
same place in the new prefix, and the old part with lifetime 0. A router
that renumbers its LAN from the new part keeps the same subnet layout.

Tested in network namespaces (tests/netns_test.sh, both backends): a /56
without a subnet goes whole to the router; with `203.0.113.8/30` (5
addresses) the router gets a /59.

## 4. The WAN Address of the Router

A router often asks for an address (IA_NA) next to the prefix, and some
clients drop a reply without one. The address it gets:

| Source | C backend | ucode backend |
|---|---|---|
| The ISP announces a /64 on the session (RA) | `::ffff:ffff:ffff:fffe` of that /64 for the first router, then down. The adapter gives the /64 | an address of that /64: `::ffff:ffff:ffff:fffe` for the first router, then down; or EUI-64 with `option ipv6_address 'eui64'` |
| The ISP gives the ONT an address by DHCPv6 (IA_NA) | that address, to the first router | that address, to the first router |
| Neither | the last but one address of the part of the router (`<part>:ffff:ffff:ffff:fffe` for a /64) | the same |

The address of the ISP comes first, then the /64, then the prefix. The C
backend takes both from the adapter (`S6_ADDR`, `S6_RA`); `nijika-luna` has them.

**An ISP that only announces a /64**, without DHCPv6: the C backend delegates that
/64 to the first router, with an address of it. The ISP routes the whole /64 to the
session, so the router needs no NDP proxy for its LAN. The ucode backend gives
an address only. Tested in network namespaces, not with an ISP.

With the /64 of the ISP, both backends also announce that /64 on the
port without the on-link flag and routes it there; the ONT takes
`::ffff:ffff:ffff:ff00` of it for its ICMPv6 errors
([FINDINGS.md](FINDINGS.md), section 5). Each PPPoE session has a /64 of its
own, so the same interface identifier on two units of two customers is no
clash.

## 5. Router Settings

**MikroTik RouterOS**:

```
/ip dhcp-client add interface=ether1 add-default-route=yes use-peer-dns=yes
/ipv6 dhcp-client add interface=ether1 request=address,prefix pool-name=isp6 add-default-route=yes
/ipv6 address add interface=bridge from-pool=isp6
/interface ethernet set ether1 mtu=1492
```

With a routed subnet, each router on the switch gets its own /32 and its own
part of the prefix with the same commands.

**OpenWrt router** (`/etc/config/network`):

```
config interface 'wan'
	option device 'eth1'
	option proto 'dhcp'

config interface 'wan6'
	option device 'eth1'
	option proto 'dhcpv6'
	option reqaddress 'try'
	option reqprefix 'auto'

config device
	option name 'eth1'
	option mtu '1492'
```

`udhcpc` of OpenWrt applies option 121 (`classlessroute`, on by default): the
route to 198.51.100.1 on the link, then the default route through it.

The WAN MTU of 1492 matters with a MediaTek PPE: a UDP flow the PPE has bound
can send packets over the PPP MTU, and the ISP drops them without an error
([ACCELERATION.md](ACCELERATION.md)). TCP is covered by the MSS rules of the
ONT in any case.

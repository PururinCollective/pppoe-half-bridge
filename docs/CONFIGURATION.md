# PPPoE Half-Bridge Configuration

This page is used to configure the parameters for PPPoE Half-Bridge: the UCI
settings, the command line, the WebGUI, and the OpenWrt network and firewall
for the platform `openwrt`.

## 1. Settings (`/etc/config/halfbridge`, section `main`)

| Option | Default | Description |
|---|---|---|
| `enabled` | `0` | `1`: PPPoE Half-Bridge on |
| `backend` | `auto` | `auto`, `c`, `ucode` ([C-AND-UCODE.md](C-AND-UCODE.md)) |
| `platform` | `auto` | `auto`, `openwrt`, `realtek-luna`, `econet-en7523`, `nijika-luna` ([PLATFORM.md](PLATFORM.md)) |
| `wan` | `wan` | platform `openwrt`: the netifd interface of the PPPoE session |
| `wan6` | `wan6` | platform `openwrt`: the netifd interface of DHCPv6 on the session |
| `port` | platform | the Half-Bridge port (`lan4`, `eth0.2.0`, `eth2`) |
| `bridge` | platform | the LAN bridge the port leaves (`br-lan`, `br0`) |
| `address` | `198.51.100.1` | gateway and management address on the port (RFC 5737) |
| `subnet` | empty | routed subnet `A.B.C.D/N`, N 24-30 ([ROUTED-SUBNET-IPV6.md](ROUTED-SUBNET-IPV6.md)) |
| `lease_time` | `300` | DHCP lease time in seconds: `300`, `600`, `1800`, `3600` |
| `dns` | empty | list of DNS servers for the router, IPv4 and IPv6, at most 4 of each; empty: those of the ISP |
| `ipv6` | `1` | `1`: the delegated prefix to the router(s) |
| `ipv6_address` | `default` | ucode backend: `default` (`::ffff:ffff:ffff:fffe` of the ISP /64) or `eui64` |
| `use_reconfigure` | `0` | `1`: DHCPv4 FORCERENEW and DHCPv6 Reconfigure ([RECONFIGURE.md](RECONFIGURE.md)) |
| `firewall` | platform | `iptables`, `nft` (fw4), `none` |
| `table` | `2700` | routing table of the port |
| `pref` | `27000` | priority of the rules, ahead of the stock rules |

Platform settings: `realtek-luna`: `switch_port` (0), `wan_index` (0).
`econet-en7523`: `phy` (15), `run` (command prefix of the stock tools),
`ready_file`.
`nijika-luna`: `management` (`192.168.1.1/24`, the address of the stick that
stays reachable on the port), `session_dir` (`/var/run/nijika`).

A changed setting restarts the service (`procd` reload trigger).

## 2. Command Line

| Command | Function |
|---|---|
| `halfbridge` or `halfbridge status [--json]` | PPPoE Half-Bridge Status |
| `halfbridge enable`, `halfbridge disable` | the role on or off |
| `halfbridge use-reconfigure on\|off` | Use Reconfigure |
| `halfbridge ipv6 on\|off` | IPv6 Prefix Delegation |
| `halfbridge address6 default\|eui64` | router address in the ISP /64 (ucode) |
| `halfbridge subnet A.B.C.D/N\|none` | Routed Subnet (checked before it is saved) |
| `halfbridge lease 300\|600\|1800\|3600` | Lease Time |
| `halfbridge dns <server ...>\|none` | DNS servers for the router |
| `halfbridge port <device>` | the Half-Bridge port |
| `halfbridge backend auto\|c\|ucode` | the backend |
| `halfbridge clear` | Clear Static Leases: every lease goes, the link goes off and on |

`halfbridge status --json` prints `/tmp/halfbridge/state.json`, written by the
backend: state, addresses, pool, leases (expiry against the `now` field).

## 3. WebGUI

With `luci-app-halfbridge`: Network > PPPoE Half-Bridge.

| Part | Content |
|---|---|
| PPPoE Half-Bridge Status | state, backend and platform, port, PPP interface, PPPoE address, ISP gateway, MTU, link, routed subnet, addresses of the port, DHCP and DHCPv6 server, IPv6 prefix and part, router /64, Use Reconfigure (every 5 s) |
| General Settings | Enable, Half-Bridge Port, Routed Subnet, Lease Time, DNS Server, Use Reconfigure |
| IPv6 Settings | IPv6 Prefix Delegation, Router IPv6 Address |
| Advanced Settings | Backend, Platform, PPPoE Interface, DHCPv6 Interface, LAN Bridge, Gateway Address, Firewall, Routing Table, Rule Priority |
| DHCP Lease Table | host name, MAC address, IP address, expires, static |
| DHCPv6 Prefix Delegation Table | prefix, link-local address, DUID, expires, static; Refresh, Clear Static Leases |

Save & Apply writes `/etc/config/halfbridge`; the service restarts with it.
The page reads `/tmp/halfbridge/state.json` and runs `halfbridge clear`
(rpcd ACL `luci-app-halfbridge`).

## 4. Platform `openwrt`: Network and Firewall

OpenWrt holds the PPPoE session. Example for a device with the ports `lan1` to
`lan4` and `wan`, the ISP on VLAN 500, `lan4` as the Half-Bridge port.

`/etc/config/network`:

```
config device
	option name 'br-lan'
	option type 'bridge'
	list ports 'lan1'
	list ports 'lan2'
	list ports 'lan3'
	# lan4 is not a member: it is the Half-Bridge port

config interface 'lan'
	option device 'br-lan'
	option proto 'static'
	option ipaddr '192.168.1.1'
	option netmask '255.255.255.0'
	# no ip6assign: the delegated prefix goes to the router on lan4

config interface 'wan'
	option device 'wan.500'
	option proto 'pppoe'
	option username 'user@isp'
	option password 'PASSWORD'
	# IPv6CP on the session; DHCPv6 runs in wan6
	option ipv6 '1'

config interface 'wan6'
	option device '@wan'
	option proto 'dhcpv6'
	option reqaddress 'try'
	option reqprefix 'auto'
```

`/etc/config/firewall`: a zone for the port, so fw4 adds it to its flowtable;
the Half-Bridge rules come first in the input and forward chains and decide
for it:

```
config defaults
	option flow_offloading '1'
	option flow_offloading_hw '1'

config zone
	option name 'halfbridge'
	list device 'lan4'
	option input 'DROP'
	option output 'ACCEPT'
	option forward 'DROP'
```

`/etc/config/halfbridge`:

```
config halfbridge 'main'
	option enabled '1'
	option port 'lan4'
	option wan 'wan'
	option wan6 'wan6'
```

Then `/etc/init.d/network reload; /etc/init.d/firewall reload;
/etc/init.d/halfbridge enable; /etc/init.d/halfbridge start`.

Not used on this platform: `dnsmasq` and `odhcpd` on the port. The port has no
netifd interface; the service sets its addresses.

## 5. Platforms `realtek-luna` and `econet-en7523`

On these the stock stack holds the session, and the firmware that ships the
package does the Device Role step (the PPPoE WAN without NAT, the port out of
the port mapping of the other WANs). The adapters follow the session only.
NijikaWrt and the RemixWrt IIDX ONT have this step in Quick Setup > Device
Role.

## 6. PPPoE Half-Bridge Status

```
PPPoE Half-Bridge Status

  PPPoE Half-Bridge   : Enabled
  Backend             : ucode (openwrt)
  State               : up
  Half-Bridge Port    : lan4
  PPP Interface       : pppoe-wan
  PPPoE Address       : 100.64.0.3
  ISP Gateway         : 10.0.0.1
  MTU                 : 1492
  Gateway on Port     : 198.51.100.1
  Routed Subnet       :
  Link                : Up
  Use Reconfigure     : Enabled
  IPv6                : Enabled
  Delegated Prefix    : 2001:db8:1200::/56
  DHCP Lease          : 100.64.0.3 02:00:00:00:00:01 router, 287 s
  DHCPv6 Lease        : 2001:db8:1200::/56 via fe80::1:2ff:fe00:1, 287 s
```

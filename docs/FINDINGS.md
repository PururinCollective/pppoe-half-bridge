# PPPoE Half-Bridge Findings: Realtek and MediaTek ONT

This page shows the findings of the two ONT ports that implement PPPoE
Half-Bridge: NijikaWrt on a Realtek ONT and RemixWrt IIDX on a MediaTek
(EcoNet/Airoha) ONT. Both run an OpenWrt userland beside the stock vendor
stack. The vendor stack keeps the PPPoE session and the hardware path; OpenWrt
gives the PPPoE address to the router behind the ONT.

The values in this page come from the commits, the documentation and the UART
logs of the two projects. Items marked "measured" were measured on a unit.
Items marked "not tested" were not.

## 1. Function

In a plain bridge the router runs PPPoE on its own CPU. In PPPoE Half-Bridge
the ONT runs PPPoE and the router does plain routing:

```
        ISP (PPPoE server, BNG)
                 |
          GPON / XGS-PON
                 |
+----------------+-----------------------------------------------+
| ONT            |                                               |
|   ppp<n>  PPPoE session, address 100.64.0.3 taken off,         |
|           198.51.100.1 peer <ISP gateway> in its place         |
|                 |  hardware path: Realtek FC / MediaTek PPE    |
|                 |  (routed, no NAT on the ONT)                 |
|   port    out of the LAN bridge, 198.51.100.1/32, proxy ARP    |
|           DHCP:   100.64.0.3/32, gateway 198.51.100.1,         |
|                   options 121 and 249, MTU 1492, ISP DNS       |
|           DHCPv6: the delegated prefix (IA_PD), RA from fe80::1|
+----------------+-----------------------------------------------+
                 |
        Router WAN (DHCP client, DHCPv6-PD client)
        100.64.0.3/32, default via 198.51.100.1
```

* The router has the public address. NAT, the firewall and the LAN are on the
  router.
* The ONT has no IPv4 Internet connection of its own while the role is on.
  198.51.100.1 (RFC 5737, TEST-NET-2) is the gateway of the router and the
  management address of the ONT on the port. 192.0.2.1 was used first and was
  changed: some ISPs use 192.0.2.1 as their PPPoE gateway (NijikaWrt commit
  "PPPoE Half-Bridge collab Peter-PON", 2026-12-15).

## 2. Hardware and software

| Item | Realtek (NijikaWrt) | MediaTek (RemixWrt IIDX ONT) |
|---|---|---|
| Unit | D-Link DPN-FX3060V A1 and B1 | RemixWrt IIDX ONT |
| SoC | RTL9607DQ, network engine CA8277 | EcoNet/Airoha EN7523 |
| CPU | Cortex-A55, AArch64 | 2x Cortex-A53, running AArch32 |
| Stock kernel | Linux 5.10.70 (Realtek) | Linux 4.4.115 |
| Stock libc | glibc 2.30 | glibc 2.22, soft-float EABI5 |
| OpenWrt userland | 25.12, armsr/armv8 (aarch64, musl) | 25.12, mediatek/mt7629 arm_cortex-a7 (soft-float, musl) |
| Stock stack | chroot `/rtk` | chroot `/mtk` |
| PPPoE client | stock `spppd` | stock `pppd` |
| DHCPv6 client of the WAN | stock `dhclient -6` | stock `dhcp6c` |
| Hardware path | FC flow engine `fc_8277c.ko` | PPE, `hw_nat.ko` |
| Firewall | stock iptables (legacy) | stock iptables (legacy) |
| Half-Bridge port | LAN1 (`eth0.2.0`, switch port 0) | LAN2 (`eth2`, 2.5G, PHY EN8811H) |
| DHCP and DHCPv6 servers | C: `nbdhcpd`, `nbdhcp6d` | ucode: `remix.hb4`, `remix.hb6` |
| Service loop | ash: `/usr/libexec/nijika/halfbridge` | ucode: `/usr/libexec/remix/halfbridge.uc` |

Both images remove `dnsmasq`, `odhcpd`, `odhcp6c`, `ppp`, `firewall4` and
`nftables` from the OpenWrt set: the stock stack owns the network. The
Half-Bridge servers are written for the project for this reason, and for
three functions that `dnsmasq` and `odhcpd` do not give together: a /32 lease
with a gateway outside the subnet (option 121), DHCPv4 FORCERENEW with the
RFC 6704 nonce, and prefix delegation of parts of a prefix the device itself
received.

## 3. The session of the stock stack

### Realtek

* The PPPoE WAN is record 0 of `ATM_VC_TBL` (PON_0). `ChannelMode 2` is
  PPPoE. The PPP unit is bits 8-15 of `ifIndex` (255: none).
* `spppd` keeps no file with the address: the address is the one on
  `ppp<n>`. The DNS servers are in `/var/ppp/resolv.conf.<ppp>`
  (`<dns>@<address>` lines).
* At the end of a session `spppd` runs `/var/ppp/ifdown_<ppp>`. The service
  adds one line to it that writes an event file. The stock stack writes that
  script anew on a WAN change, so the line is added again every 60 s.
* The delegated prefix is in `/var/run/dhcpcV6.leases.<ppp>`, the last
  `lease6` block (prefix, `starts`, `preferred-life`, `max-life`, DNS).
* The Device Role step is a MIB change: PON_0 `NAPT 0` (no NAT), LAN1 out of
  the port mapping (`itfGroup`) of the other WANs, both WiFi radios off, the
  LAN RA server and DHCPv6 server off. The values from before are kept for the
  way back.
* The stock stack routes by source: `from <address>` and the port mapping
  marks to the table of `ppp<n>`, rules at 27900-30000. The Half-Bridge rules
  are at 27000, ahead of them.
* At boot `eth0.2` exists some seconds before the stock stack makes the bridge
  port `eth0.2.0`. With `eth0.2` taken, LAN1 stayed in `br0` as well, and a
  router on LAN1 could get an address of another network (seen on the B1,
  UART log). The service waits for the bridge port.
* The link of LAN1: `diag rt_port set port 0 state disable|enable`.

### MediaTek

* A WAN set to Route, PPPoE gives `ppp<n>` on `nas0_0`, and
  `/var/run/ppp<n>/` in the chroot: `interface.conf` (`ServiceList` with
  `INTERNET`, `ISP=2` for PPPoE), `status`, `ip`, `gateway`, `dns`, and from
  `dhcp6c`: `orgpd6` (the prefix as delegated), `pd6`, `pd6_vtime`,
  `pd6_ptime` (seconds from the time of the file), `dns6`, `ip6` (IA_NA).
* The stock stack adds `from <address> lookup 100` and a default route in
  table 100 and main. Its rules start at 32700.
* Taking the PPPoE address off `ppp<n>` does not disturb the stock stack.
* `pppd` counts its reconnects. From the sixth on it waits 90 s before each
  one (seen in a capture: PADT, 90 s, then PADI). Only a restart of `pppd`
  resets the count.
* The stock boot dialed three sessions in the first 73 s: the first start,
  a `SIGHUP` from the PON service at 43 s, and the boot stage 2 restart at
  60 s. RemixWrt binds a wrapper over the stock `pppd` that waits for stage 2:
  one session.
* `ifconfig eth2 down` leaves the link up. The power-down bit of the PHY
  takes it down: EN8811H at MDIO address 15, register 0, bit 11
  (`ethphxcmd miiw 15 0 1940`, `1140` back). Measured: the PC lost the link
  and got it back.
* An ISP can announce a /64 on the session by RA, next to the prefix it
  delegates by DHCPv6. The stock stack leaves it unused while DHCPv6 is on.
  The ucode service asks for it itself on `ppp<n>` and gives it to the router
  for its own WAN address.
* Some ISPs give an address by DHCPv6 (IA_NA): the stock client keeps it in
  `ip6`. That address goes to the first router as it is.

## 4. The common method

Both ports do the same steps. pppoe-half-bridge implements them once in
`package/halfbridge/files/usr/share/halfbridge/lib.sh`.

1. **Address swap on `ppp<n>`.** `198.51.100.1 peer <ISP gateway>` is added
   first, then the PPPoE address is removed. The routes through `ppp<n>` stay:
   the last address of an interface takes its routes with it. With the same
   peer, 198.51.100.1 is a secondary address of the PPPoE address, and the
   kernel deletes a secondary together with its primary unless
   `promote_secondaries` is 1 on `ppp<n>` (found on the B1: `ppp<n>` was left
   without an address).
2. **The port leaves the LAN bridge** and gets `198.51.100.1/32`, proxy ARP,
   no ICMP redirects.
3. **Policy routing** ahead of the stock rules. NijikaWrt used `to <address>
   lookup main`; RemixWrt a table of its own (2700) with `iif <port>` and
   `to <address>` rules. pppoe-half-bridge uses the table of its own on every
   platform: it does not depend on the main table having a default route.
4. **DHCP**: the PPPoE address as a /32, router 198.51.100.1, options 121 and
   249 (`198.51.100.1/32` on the link, then the default route through it), the
   PPP MTU (option 26), the DNS servers of the session.
5. **Firewall**: chains of their own, jumped to first (the stock stack
   rebuilds its chains: checked every 10 s). The port and `ppp<n>` reach each
   other and nothing else. The port forwards only from its own addresses
   (BCP 38). No NAT and no SPI: the router has the address.
6. **PPPoE down**: the link of the port goes off, so the router sees it and
   asks again. With use-reconfigure the link stays on
   ([RECONFIGURE.md](RECONFIGURE.md)).

## 5. MTU and PMTU (MediaTek, measured 2026-12-18)

The PPP MTU is 1492, the port and the LAN of the router 1500. Two faults broke
IPv6 for some sites behind a RouterOS 7.25.3 router (its own MSS rules off):

* The ONT sent ICMPv6 Packet Too Big from `fe80::1`: in the role it has no
  global IPv6 address. A router does not forward a link-local source to its
  LAN, so the hosts never learnt the MTU (`Icmp6OutPktTooBigs` 17129 after 7 h).
* The MSS rule was clamp-to-PMTU both ways. Toward the port that is the 1500
  of the port: an MSS of 1440 from a server reached the hosts unchanged, and
  they sent 1500-byte segments. Uploads to one CDN hung at 0 bytes; a large TLS
  ClientHello (post-quantum key share) failed the same way.

The fix, in both backends of this project:

* The MSS of each SYN is set from the PPP MTU both ways (`--set-mss`, 1452 for
  IPv4 and 1432 for IPv6 at 1492). The kernel never raises an MSS with it.
* The port gets a /128 in the /64 of the ISP, `::ffff:ffff:ffff:ff00`, below
  the router addresses, so Packet Too Big leaves from a global address. From
  `ppp<n>` only ICMPv6 and replies reach that address (the stock INPUT policy
  is ACCEPT). Without a /64 of the ISP there is no such address; the MSS still
  covers TCP. The ucode backend reads the RA of the ISP itself, the C backend
  needs an adapter that does.

Result on the unit: the PC got `Packet too big: mtu=1492` from that address,
the CDN upload went through, the MSS seen from those sites became 1432.

## 6. Hardware path (summary)

| | Realtek FC | MediaTek PPE |
|---|---|---|
| Measured | B1, 2026-12-15 | 2026-12-17, Lab OLT, RB5009 as PPPoE server, PC at 1 GbE |
| IPv4 | 253-320 Mbit/s down, CPU 93-97 % idle (limit: the test path) | TCP 935 up / 927 down, UDP 899 Mbit/s (0.09 % loss) |
| IPv6 | 476 Mbit/s down | TCP 893 up / 716 down |
| Bound as | FC flows between `ppp<n>` and the port outside `br0` | `IPv4_NAPT` (same addresses before and after), `IPv6_5T` |
| CPU path | 160-215 Mbit/s (A1, `hwnat 0`, CAKE) | ppp0 and eth2 counters moved by some ten packets in 8 s |

Details, the PPE MTU fault and the requirements for line rate:
[ACCELERATION.md](ACCELERATION.md).

## 7. Differences between the two ports

| Item | NijikaWrt (C) | RemixWrt IIDX ONT (ucode) | pppoe-half-bridge |
|---|---|---|---|
| Routes | main table, `to` rules | table 2700, `iif` and `to` rules | table 2700 on both backends (`nbdhcp6d -T`) |
| FORCERENEW without a nonce | not sent, link off and on | sent unsigned | not sent, link off and on (RFC 3203 section 4) |
| ISP /64 by RA for the router address | no | yes | ucode backend; C backend with `S6_RA` of the adapter |
| Own /128 for ICMPv6 errors | no | yes | ucode backend |
| EUI-64 router address | no | yes (`ipv6_address eui64`) | ucode backend |
| MSS | clamp-to-PMTU toward `ppp<n>` | `--set-mss` both ways | `--set-mss` both ways |
| Management from the port | SSH, HTTP, ping | SSH, HTTP, ping | SSH, HTTP, HTTPS, ping |
| Key file | `keys4`, `keys6` (text) | `keys.json` | per backend, mode 600 |

## 8. Not tested

* 2.5G on the MediaTek port, a router other than a PC on the MediaTek unit,
  an ISP routed subnet outside the namespace tests.
* use-reconfigure on RB5009 hardware or against an ISP. It was tested with
  RouterOS 7.25.3 CHR as client and as reference server.
* The generic OpenWrt platform of this project (`platform openwrt`) on a
  device. It was tested in network namespaces only (tests/netns_test.sh).

## 9. Nijika Luna (platform `nijika-luna`)

Own firmware for GPON sticks with the Realtek RTL9602C: Linux 6.18, busybox,
pppd 2.5.5, no OpenWrt and no stock stack. C backend. Tested 2026-12-27 on an
HSGQ M110, Lab OLT, MikroTik as PPPoE server, a PC as the router (namespace
with macvlan), all over the CPU.

| Item | Result |
|---|---|
| DHCP, ping, 1492 bytes without fragments, HTTPS | passed |
| TCP, 4 streams | 88 Mbit/s up, 90 Mbit/s down |
| Router off and on | same address, the session stays |
| Session ended without a PADT | the server gave the next session another address |

* `ip` of busybox takes routing tables up to 1023: set `table`, the default
  2700 does not work.
* pppd 2.5.5 runs its scripts by a file number: `$0` is not the name of the
  script. ip-up and ip-down need a file each.
* The port is the only way to the management address of the stick. The adapter
  puts a rule for that address ahead of `HALFBRIDGE_IN`, sends its subnet to
  the main table (proxy ARP answers for the other hosts there otherwise), and
  leaves the link on. A router hears of a new address at its next renewal.
* The kernel took the management address for its ICMP errors to the router. The
  route to the router names the gateway address now (`src`).
* In the hardware (L34 engine of the switch, driver of Nijika Luna), the same
  day: 939 Mbit/s up and 895 down at MTU 1500, 940 up and 910 down at 1492.
  The way to the PPPoE server is 1 Gbit/s.
* Not tested: `use_reconfigure`, a routed subnet, IPv6 (no DHCPv6 client).

# Hardware Acceleration (PPE / FC) and Line Rate

This page shows how PPPoE Half-Bridge keeps the PPPoE and routing work in the
hardware path of the ONT, the measured rates of the two ports, and the
conditions for line rate.

## 1. Why Half-Bridge for Line Rate

PPPoE adds a header to every packet. A router that cannot offload PPPoE does
the encapsulation, the decapsulation and the MSS work on its CPU, packet by
packet: many routers reach their CPU limit below a 1 Gbit/s or 2.5 Gbit/s
line in PPPoE, and the same router does far more with plain IPoE.

In PPPoE Half-Bridge the ONT terminates PPPoE, and its packet engine does the
PPPoE header and the layer 3 forwarding:

```
router (IPoE, plain routing) <-> port <-> [ PPE / FC: route + PPPoE ] <-> PON
                                           ^ first packets of a flow on the CPU,
                                             then the flow is bound in hardware
```

* The router sees DHCP and plain Ethernet frames. Its own NAT and firewall
  run without PPPoE, so its hardware NAT (where it has one) works as on IPoE.
* The ONT forwards layer 3 only: no NAT for the router address, no SPI. The
  packet engine binds the flow like any routed flow.

## 2. Measured

| | Realtek FC (NijikaWrt) | MediaTek PPE (RemixWrt IIDX ONT) |
|---|---|---|
| Engine | FC flow engine `fc_8277c.ko`, CA8277 network engine | PPE, `hw_nat.ko` |
| Unit, date | DPN-FX3060V B1, 2026-12-15 | 2026-12-17 |
| Test path | test PPPoE server behind a GPON OLT stick | Lab OLT, MikroTik RB5009 as PPPoE server, PC at 1 GbE |
| IPv4 | 253-320 Mbit/s down, CPU 93-97 % idle, no softirq load | TCP 935 up / 927 down, UDP 899 Mbit/s up (0.09 % loss) |
| IPv6 | 476 Mbit/s down | TCP 893 up / 716 down |
| Limit | the test path, not the ONT | the 1 GbE port of the PC; the PPP profile had a 1 Gbit/s queue |
| Proof of offload | CPU idle during the transfer | `ppp0` and `eth2` counters moved by some ten packets in 8 s |
| Bound as | FC flows between `ppp<n>` and the port outside `br0` | `IPv4_NAPT` (same addresses before and after), `IPv6_5T` |
| CPU only | 160-215 Mbit/s down (A1, `hwnat` 0, CAKE: two cores at 100 % softirq) | not measured |

2.5G was not measured on either unit.

## 3. Conditions for Line Rate

1. **Terminate PPPoE on the ONT with the vendor PPPoE client** whose sessions
   the engine knows (`spppd`, stock `pppd`). The engine learns the PPPoE
   session and does the header in hardware.
2. **Route, do not bridge, the port.** The port leaves the LAN bridge and has
   an address of its own (198.51.100.1/32): the flow has a layer 3 egress
   port, which is what the engine binds. The MediaTek PPE binds by the FOE
   entry in the skb and the port the packet leaves by; it does not ask for
   `br0` or for a NAT. The port has a tag of its own in the IPv4 and IPv6
   path.
3. **No NAT on the ONT.** Realtek PON_0 is set to `NAPT 0`. The MediaTek PPE
   binds the routed flow as `IPv4_NAPT` with the same addresses before and
   after. A NAT on the ONT would do the work of the router twice.
4. **A short firewall path.** The Half-Bridge chains are short, the MSS rules
   match TCP SYN only, and established flows are not marked or sent to the
   CPU. Rules that mark every packet, or a conntrack helper on the flow, can
   keep it on the CPU.
5. **No software qdisc on the path.** A flow bound in hardware never reaches
   a Linux qdisc. Software QoS (CAKE, fq_codel) on the ONT needs the hardware
   path off (Realtek `/proc/fc/ctrl/hwnat` 0), and the CPU then forwards
   160-215 Mbit/s on the Realtek A1. Shape on the router instead, or use the
   hardware QoS of the stock stack (queues and meters of the engine).
6. **The router WAN MTU is the PPP MTU** (1492), see section 4.
7. **IPv6 in hardware as well.** The MediaTek `PPE_FLOW_CFG` has the IPv6
   3-tuple, 5-tuple and 6RD types on; the delegated prefix is routed, not
   bridged, so IPv6 flows bind as `IPv6_5T`.

## 4. The PPE and Packets over the PPP MTU (MediaTek)

The MSS rules cover TCP, and any packet the CPU forwards. A flow the PPE has
bound is different. Measured from the PC with 1500-byte UDP: a new flow got
Fragmentation Needed or Packet Too Big from the ONT; a bound flow got nothing,
with or without DF, and the far end got nothing either. `FragFails` and
`OutDestUnreachs` of the ONT did not move: its CPU never saw those packets.

* `hw_nat.ko` sets `PPE_MTU_VLYR_0..4` to 2000-2016 at start (large packet
  support), `PPE_MTU_DRP` to 0. A bound flow can send a 1500-byte packet: the
  PPE makes a 1508-byte PPPoE frame of it, and the ISP drops it.
* The EN7523 has a WAN MTU per WAN, 16 slots of 14 bits
  (`ppemgr wanmtu set <wan_idx> <mtu>`). The stock stack sets none: all 16
  were `0x3fff`.
* Setting slot `n` of `ppp<n>` to the PPP MTU (RemixWrt r31) was **wrong**: for
  an IPv4 download the PPE counts the whole frame (Ethernet, VLAN, PPPoE),
  1501-1520 bytes for a 1492-byte packet, and drops what is over. IPv4
  downloads fell to some 50 Mbit/s on a 2 Gbit/s line. Measured with four
  downloads (2026-12-18): slot 1492: 50 Mbit/s, 1500: 67, 1520: 687, 2000:
  578, 16383: 567. For an upload it counts the IP packet. No value does both,
  so the slots stay at the stock value 16383 (r32), and pppoe-half-bridge
  does not set them.
* Result: a UDP flow the PPE has bound can still send over the PPP MTU and
  lose those packets. A router whose WAN MTU is the PPP MTU never sends them.
  On RouterOS: `/interface ethernet set <wan> mtu=1492`.

## 5. Generic OpenWrt (platform `openwrt`)

On a device where OpenWrt itself holds the PPPoE session (`proto pppoe`), the
hardware path is the flow offload of fw4:

* `uci set firewall.@defaults[0].flow_offloading=1` (software flow offload),
  and `flow_offloading_hw=1` on a SoC with a PPE driver. The MediaTek PPE
  driver of mainline Linux (`mtk_ppe`, MT7621, MT7622, MT7981, MT7986,
  MT7988) offloads flows with PPPoE encapsulation.
* The port device must be in a fw4 zone: fw4 builds its flowtable from the
  devices of its zones. A flow between `pppoe-wan` and a device outside every
  zone is not offloaded ([CONFIGURATION.md](CONFIGURATION.md), section 3).
* The fw4 rules of pppoe-half-bridge
  (`/usr/share/nftables.d/chain-pre/forward/halfbridge.nft`) accept only new
  connections. Established flows go on to the `flow add @ft` rule of fw4.
* The MSS rules are in a table of their own (`inet halfbridge`), at the
  mangle priority.

Realtek PON SoCs are not supported by mainline OpenWrt (its `realtek` target
is for the RTL83xx and RTL93xx switches); there the vendor stack keeps the
hardware path (platform `realtek-luna`).

Not tested on a device: this platform was tested in network namespaces only.

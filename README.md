<p align="center">
  <img src="docs/img/banner1.svg" alt="PPPoE Half-Bridge, Open PON Foundation" width="100%">
</p>

# PPPoE Half-Bridge for OpenWrt

**A project of the Open PON Foundation.** Project lead by Anime4000/RTL960x.

PPPoE Half-Bridge keeps the PPPoE session on the ONT, with the hardware
acceleration of its packet engine, and gives the PPPoE address to the router
behind it by DHCP. The router has the public address and does plain IPoE
routing: no PPPoE on its CPU.

> Experimental. The C servers and the ucode modules ran on a Realtek and a
> MediaTek ONT in their original projects ([findings](docs/FINDINGS.md)).
> The packages of this repository were tested on the host, in network
> namespaces, not yet on a device.

```
 ISP ==PPPoE== ONT [ ppp<n> -> PPE / FC, routed ] --port-- Router WAN (DHCP)
                    198.51.100.1 on ppp<n> and port          100.64.0.3/32
                                                             via 198.51.100.1
```

## Features

| Feature | Description |
|---|---|
| PPPoE address to the router | a /32 with the gateway 198.51.100.1 (RFC 5737), options 121 and 249, the PPP MTU, the DNS servers of the ISP |
| Routed IPv4 subnet | every address of a subnet the ISP routes to the session (network and broadcast included), one /32 per router, static lease per MAC address |
| IPv6 prefix delegation | the delegated prefix by DHCPv6 IA_PD, router advertisements from `fe80::1` |
| Automatic prefix slicing | with a routed subnet, one equal part of the prefix per router (at most 16, at most /64), static per DUID, the same place in a new prefix |
| use-reconfigure | a new address or prefix reaches the router at once by DHCPv4 FORCERENEW (RFC 3203, nonce of RFC 6704) and DHCPv6 Reconfigure (RFC 8415), HMAC-MD5; the router needs `allow-reconfigure` |
| Line rate | the ONT routes in its PPE or FC flow engine: 935 Mbit/s TCP measured over a 1 GbE PC with the CPU out of the path |
| MTU | TCP MSS set from the PPP MTU both ways; ICMPv6 Packet Too Big from a global address (ucode backend) |
| Isolation | the port reaches the session only, BCP 38 source check, management of the ONT from the router addresses only |
| Two backends | C (`nbdhcpd`, `nbdhcp6d`) or ucode (one process), same settings ([why](docs/C-AND-UCODE.md)) |
| Platforms | OpenWrt with netifd PPPoE and fw4; Realtek Luna stack (NijikaWrt); EcoNet/Airoha stack (RemixWrt IIDX ONT) |
| WebGUI | LuCI page Network > PPPoE Half-Bridge (`luci-app-halfbridge`) |

## Packages

| Package | Content |
|---|---|
| `halfbridge` | `/etc/config/halfbridge`, `halfbridge` CLI, init script, platform adapters, plumbing, fw4 includes |
| `halfbridge-c` | C backend: `nbdhcpd`, `nbdhcp6d`, `run-c` (architecture dependent) |
| `halfbridge-ucode` | ucode backend: `halfbridge.hb4`, `halfbridge.hb6`, `halfbridge.md5`, `run.uc` (architecture independent) |
| `luci-app-halfbridge` | WebGUI: Network > PPPoE Half-Bridge, the settings, the status, the DHCP and DHCPv6 lease tables, Clear Static Leases (Apache-2.0) |

## Quick Setup

1. Install `halfbridge` and one backend.
2. Take the Half-Bridge port out of the LAN bridge and set the PPPoE WAN
   ([CONFIGURATION.md](docs/CONFIGURATION.md)).
3. `halfbridge port lan4`, then `halfbridge enable`, or Network > PPPoE
   Half-Bridge in LuCI with `luci-app-halfbridge`.
4. On the router: WAN DHCP, DHCPv6 with prefix delegation, WAN MTU 1492.
5. Optional: `halfbridge use-reconfigure on` here, `allow-reconfigure=yes`
   on the router ([RECONFIGURE.md](docs/RECONFIGURE.md)).

## Documentation

| Page | Content |
|---|---|
| [FINDINGS.md](docs/FINDINGS.md) | the Realtek and the MediaTek ONT: stock stack, method, MTU, differences |
| [C-AND-UCODE.md](docs/C-AND-UCODE.md) | why C on Realtek, why ucode on MediaTek, when to use which |
| [RECONFIGURE.md](docs/RECONFIGURE.md) | use-reconfigure and allow-reconfigure, protocol, timeline |
| [ROUTED-SUBNET-IPV6.md](docs/ROUTED-SUBNET-IPV6.md) | routed IPv4 subnet, prefix delegation and slicing, router settings |
| [ACCELERATION.md](docs/ACCELERATION.md) | PPE and FC hardware path, measured rates, conditions for line rate |
| [CONFIGURATION.md](docs/CONFIGURATION.md) | settings, CLI, OpenWrt network and firewall |
| [PLATFORM.md](docs/PLATFORM.md) | the platform adapter functions, a new adapter |
| [DEVELOPMENT.md](docs/DEVELOPMENT.md) | source tree and tests |
| [ADOPTING.md](docs/ADOPTING.md) | GPL obligations and credits for a firmware, notes for AI agents |

## Members

PPPoE Half-Bridge is used by these Open PON Foundation projects:

| Project | Repository |
|---|---|
| Peter-PON | https://github.com/metal-stress/peter-pon-openwrt-falcon |
| rtk-pon | https://github.com/AliLostInTheDark/openwrt-rtkpon |
| NijikaWrt | https://github.com/PururinCollective/dpn-fx3060v-openwrt |
| RemixWrt IIDX RT  | https://github.com/PururinCollective/sk-g7220-openwrt |
| RemixWrt IIDX ONT | |

## Credits

* Anime4000: project lead, the [RTL960x](https://github.com/Anime4000/RTL960x)
  project, NijikaWrt and RemixWrt
* Ryukura (ryukora), syahpian and Karen Zayn (karenzayn): co-authors and
  testers of PPPoE Half-Bridge
* Peter-PON: next generation ONT in SFP, OpenWrt on FALC ON SFP sticks
* NijikaWrt: the design, the C servers `nbdhcpd` and `nbdhcp6d`
* RemixWrt IIDX: the ucode servers, the MTU and PPE findings
* Claude (Anthropic): AI agent, co-author of the code and the documentation
* OpenWrt, ucode and busybox projects

A firmware that uses this code keeps the credits and the GPL notices:
[ADOPTING.md](docs/ADOPTING.md), [NOTICE](NOTICE).

## License

GPL-2.0-only, see [LICENSE](LICENSE). `package/luci-app-halfbridge` is
Apache-2.0, as LuCI, see its [LICENSE](package/luci-app-halfbridge/LICENSE).

---

PPPoE Half-Bridge, a project of the Open PON Foundation (project lead by Anime4000/RTL960x)

# Platform Adapter

This page shows the functions a platform adapter gives to PPPoE Half-Bridge.
An adapter tells where the PPPoE session is, how the port is switched, and
which tools run the firewall. Both backends use the same adapter.

Adapters: `package/halfbridge/files/usr/share/halfbridge/platform/<name>.sh`,
sourced by `lib.sh` (`hb_config`). `platform auto` takes `realtek-luna` when
`/usr/libexec/rtk/run` and `/rtk/bin` exist, `econet-en7523` when
`/mtk/userfs` exists, else `openwrt`.
`nijika-luna` is not detected: the firmware sets it.

## 1. Functions

| Function | Sets or does |
|---|---|
| `pf_defaults` | `PF_PORT`, `PF_BRIDGE` (defaults of the port and the bridge), `PF_FW` (`iptables` or `nft`), `PF_IP`, `PF_IPT`, `PF_IP6T` (commands; a chroot runner may come first). Optional: `PF_CONNTRACK=0` for a kernel without connection tracking |
| `pf_ready` | 0 when the stack that holds the session is up and the port exists |
| `pf_session` | `S_UP` (1: up), `S_PPP`, `S_IP` (may be empty after the swap when the stack keeps no file of it), `S_GW`, `S_MTU`, `S_DNS`. Optional, C backend: `S_MTU6`, the MTU for IPv6 when it is less |
| `pf_delegated` | `S6_PD` (prefix/length), `S6_PREF`, `S6_VALID` (ends of the lifetimes, epoch seconds), `S6_DNS`, `S6_ADDR` (IA_NA of the ISP). Optional, C backend: `S6_RA` (the /64 the ISP announces on the session), `S6_RA_PREF`, `S6_RA_VALID` |
| `pf_link on\|off` | the link of the port, as the router sees it (PHY or switch port) |
| `pf_bridge_leave`, `pf_bridge_join` | the port out of and into `HB_BRIDGE` |
| `pf_event` | prints `down` once after the end of a session (optional) |
| `pf_attach`, `pf_detach` | install and remove a session hook (optional) |

## 2. Adapters

| | `openwrt` | `realtek-luna` | `econet-en7523` | `nijika-luna` |
|---|---|---|---|---|
| Session | `ubus call network.interface.<wan> status` | address on `ppp<n>` of WAN record 0, `/rtk/var/ppp/resolv.conf.<ppp>` | `/mtk/tmp/var/run/ppp<n>/` | `/var/run/nijika/session` of the ip-up script |
| Prefix | `ubus ... <wan6> status` (odhcp6c) | `/rtk/var/run/dhcpcV6.leases.<ppp>` | `orgpd6`, `pd6`, `pd6_vtime`, `pd6_ptime`, `dns6`, `ip6` | `/var/run/nijika/prefix` of the DHCPv6 client |
| Link | `ip link set <port> down/up` | `diag rt_port set port <n> state` | PHY register 0 bit 11 (`ethphxcmd`) | stays on: it is the way to the management address too |
| Bridge | `ip link set nomaster/master` | `ip link set nomaster/master` | `brctl delif/addif` (stock) | none |
| Firewall | fw4 (nft) | stock iptables | stock iptables | iptables, with a rule for the management address |
| Event | none | line in `/var/ppp/ifdown_<ppp>` | none | file `/var/run/nijika/down` of the ip-down script |

## 3. A New Adapter

1. Read the stock stack: where the session writes its address, gateway, DNS
   and delegated prefix, and which tool takes the link of the port down so
   that the peer sees it (an administrative down does not always stop the
   PHY: on the MediaTek ONT it does not).
2. Write `platform/<name>.sh` with the functions above. Observed behaviour
   only: no vendor code, no SDK file, no decompiler output (AGENTS.md).
3. Test it on the host with `tests/netns_test.sh` (its `test` adapter is an
   example), then on the unit with a UART log of the boot and of the role in
   use.
4. Document the findings in `docs/FINDINGS.md` and the settings in
   `docs/CONFIGURATION.md`.

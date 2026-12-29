# Backend Selection: C or ucode

This page shows why the Realtek ONT uses C and the MediaTek ONT uses ucode for
the DHCP and DHCPv6 servers of PPPoE Half-Bridge, and when to use each backend
of pppoe-half-bridge.

Both backends give the same function: the address swap, the routing table,
the firewall and the platform adapter are shared shell code
(`/usr/share/halfbridge/lib.sh`). The difference is the program that sends and
receives DHCP, DHCPv6 and router advertisements on the port.

| | C backend (`halfbridge-c`) | ucode backend (`halfbridge-ucode`) |
|---|---|---|
| Servers | `nbdhcpd`, `nbdhcp6d`: two processes, C | `halfbridge.hb4`, `halfbridge.hb6`: in the service process |
| Service loop | `run-c` (ash) | `run.uc` (ucode, uloop) |
| HMAC-MD5 | `nbreconf.c` | `halfbridge.md5` |
| Origin | NijikaWrt (Realtek) | RemixWrt IIDX ONT (MediaTek), after NijikaWrt |
| Needs | a C compiler for the target at build time; libc only at run time | `ucode`, `ucode-mod-fs`, `ucode-mod-socket`, `ucode-mod-uloop` |
| Package | per architecture | architecture independent (`PKGARCH:=all`) |

## 1. Why C on the Realtek ONT

Found in NijikaWrt:

1. **The image has no ucode socket module.** The NijikaWrt image carries ucode
   for LuCI only: `fs`, `html`, `log`, `math`, `ubus`, `uci`, `uloop` and the
   LuCI modules. There is no `socket.so`, so ucode cannot open a DHCP or ICMPv6
   socket on that image without a new package.
2. **The build already has a cross compiler.** NijikaWrt compiles its own
   helpers (`rtk-apply`, `nbannounce`, `logrelay`) with `zig cc -target
   aarch64-linux-musl -static`. AArch64 is a first-class target of every
   toolchain. Two more programs cost nothing in the build.
3. **Two libc in one system.** OpenWrt is musl; the stock rootfs in `/rtk` is
   glibc 2.30, and their library names clash. A static musl program has no
   library to load: it runs on either side of the chroot.
4. **The service loop drives stock tools.** The loop calls `flash`, `mib` and
   `diag` of the stock stack through the chroot runner. ash does that with no
   extra package; the servers are long-running programs with their own
   sockets and timers, which ash cannot be.
5. **Small and fixed footprint.** One small process per server, fixed tables
   (300 addresses, 16 prefixes), no interpreter.

## 2. Why ucode on the MediaTek ONT

Found in the RemixWrt IIDX ONT port:

1. **No compiler for the target.** The CPU runs AArch32 with a soft-float
   ABI; the stock userland is glibc 2.22 soft-float, the OpenWrt userland is
   the soft-float `arm_cortex-a7` package set of `mediatek/mt7629`. The build
   host has no ARM compiler, and the RemixWrt build uses the ImageBuilder,
   which installs prebuilt packages and compiles nothing.
2. **The modules are prebuilt packages.** `ucode`, `ucode-mod-socket` and
   `ucode-mod-uloop` are in the package feed of that target. The ImageBuilder
   installs them like any other package: no SDK, no toolchain.
3. **Architecture independent.** A `.uc` file runs on every target. The same
   package serves soft-float AArch32, AArch64, MIPS and x86.
4. **Packets as strings.** `halfbridge.hb4` and `halfbridge.hb6` take a packet
   as a string and return a string: no socket inside. The frames are tested
   byte for byte on the build host (`tests/halfbridge_test.uc`, 122 checks),
   under `qemu-arm` with the ucode of the image.
5. **No digest module.** The image has no ucode crypto module.
   FORCERENEW and DHCPv6 Reconfigure need HMAC-MD5 and nothing else, for a few
   short messages: `halfbridge.md5` is MD5 (RFC 1321) and HMAC (RFC 2104) in
   plain ucode, tested with the vectors of RFC 1321 and RFC 2202.
6. **Measured cost.** The service looks at the session every 2 s and serves
   both protocols in one process: under 1 % of the CPU on the unit.

## 3. When to use which

| Condition | Backend |
|---|---|
| The image has `ucode-mod-socket` and `ucode-mod-uloop`, or can install them | ucode |
| ImageBuilder only, no SDK or toolchain for the target | ucode |
| An unusual ABI (soft-float, old ARM) | ucode |
| The router needs its WAN address from the ISP /64 (RA on the session) | ucode |
| ICMPv6 Packet Too Big must leave from a global address | ucode |
| EUI-64 router address | ucode |
| No ucode socket module in the image, flash too small to add it | C |
| A vendor userland without OpenWrt packages (static build) | C |
| A cross compiler is in the build already (OpenWrt SDK, zig) | C or ucode |
| The fewest moving parts at run time (libc only) | C |

`option backend 'auto'` takes ucode when `/usr/bin/ucode`, `socket.so` and
`uloop.so` and the ucode backend are installed, else C.

## 4. Building the C backend

* OpenWrt SDK or buildroot: `make package/halfbridge-c/compile`. Set
  `CONFIG_HALFBRIDGE_C_STATIC=y` for a static build (a vendor userland, or two
  libc in one system).
* Outside OpenWrt, as NijikaWrt does:

```bash
zig cc -target aarch64-linux-musl -static -Os -s -Wall -Werror -Ipackage/halfbridge-c/src -o nbdhcpd package/halfbridge-c/src/nbdhcpd.c package/halfbridge-c/src/nbreconf.c
```

  For a soft-float AArch32 target: `-target arm-linux-musleabi`. This was not
  built or tested for the MediaTek ONT.

## 5. Feature differences of the two backends

| Feature | C | ucode |
|---|---|---|
| /32 lease, options 121 and 249, MTU, DNS | yes | yes |
| Routed subnet, static lease per MAC address | yes | yes |
| IPv6 prefix delegation, whole or in parts | yes | yes |
| Static prefix part per DUID, same place in a new prefix | yes | yes |
| IA_NA: an address of the delegated part of the router | yes | yes (fallback) |
| IA_NA: the ISP /64 of the session (RA), `::ffff:ffff:ffff:fffe` and down | yes, when the adapter gives it | yes |
| IA_NA: EUI-64 of the router | no | yes |
| IA_NA: the address the ISP gave by DHCPv6, to the first router | yes, when the adapter gives it | yes |
| IA_PD: the ISP /64 of the session, when the ISP delegates none | yes, when the adapter gives it | no |
| Own /128 for ICMPv6 errors | with the /64 of the ISP | yes |
| use-reconfigure (FORCERENEW, DHCPv6 Reconfigure) | yes | yes |
| Lifetime update of the ISP lease without a restart | SIGHUP | in process |
| Tested in network namespaces (tests/netns_test.sh) | 35 checks | 18 checks |

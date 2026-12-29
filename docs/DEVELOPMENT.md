# Development and Tests

This page shows the layout of the source tree and the tests.

## 1. Source Tree

| Path | Content |
|---|---|
| `package/halfbridge/` | settings, CLI, init script, `lib.sh`, platform adapters, `plumb`, fw4 includes |
| `package/halfbridge-c/` | `nbdhcpd`, `nbdhcp6d`, `nbreconf` (C, from NijikaWrt), `run-c` |
| `package/halfbridge-ucode/` | `halfbridge.hb4`, `halfbridge.hb6`, `halfbridge.md5` (from the RemixWrt IIDX ONT), `halfbridge.common`, `run.uc` |
| `package/luci-app-halfbridge/` | LuCI view `halfbridge/halfbridge.js`, menu, rpcd ACL (Apache-2.0) |
| `tools/luci-preview.py` | LuCI preview of the page without a router |
| `tests/` | the tests below |
| `docs/` | this documentation |

The packages build in an OpenWrt buildroot or SDK: copy or link `package/*`
into its `package/` directory, or add this repository as a feed.

## 2. Tests

```bash
tests/run.sh
```

| Group | Content | Needs |
|---|---|---|
| lint | SPDX header and agent reference of each source file, no em dash or en dash, the credits in NOTICE | sh |
| shell | `sh -n` of each shell file, `tests/lib_test.sh` (29 checks: subnet, pool, prefix parts, IPv6 helpers, MSS, DNS), `tests/nijika_luna_test.sh` (24 checks: session file, event, prefix, leases over a new session, management rule, routes) | busybox |
| c | `nbdhcpd` and `nbdhcp6d` build with `-Werror`; `tests/reconf_test.c` (MD5 and HMAC-MD5 vectors, key file, replay counter) | cc |
| ucode | `tests/halfbridge_test.uc` (122 checks: DHCP, DHCPv6, RA frames byte for byte, FORCERENEW and Reconfigure signatures, prefix parts); strict compile of `run.uc` | ucode with socket and uloop |
| netns | `tests/netns_test.sh c` and `ucode`: the service with a router (busybox `udhcpc`, `udhcpc6 -d`) in network namespaces of an unprivileged user, 33 checks for C and 18 for ucode | unshare, nsenter, iproute2, busybox |

The ucode of an OpenWrt image runs on the host with qemu-user. Example with
the root of an ImageBuilder build for a soft-float ARM target:

```bash
R=<ImageBuilder>/build_dir/target-arm_cortex-a7_musl_eabi/root-<target>
QEMU_LD_PREFIX=$R UCODE="qemu-arm-static -L $R $R/usr/bin/ucode" UCODE_LIB=$R/usr/lib/ucode tests/run.sh
```

`HB_LIB`, `HB_LIBEXEC` and `HB_DIR` point the scripts at the source tree for
the tests; on a device they are unset.

## 3. WebGUI Preview

`tools/luci-preview.py` serves the LuCI client framework from the `/www` of an
OpenWrt root with LuCI (for example a NijikaWrt `build/stage/www`), the
htdocs of `package/luci-app-halfbridge` over it, and answers the ubus calls of
the page: `uci` of `halfbridge` (kept in memory), `file read` of a sample
state (an up session with a routed /30), `file exec` of `halfbridge clear`.
The ubus calls are printed on stderr.

```bash
LUCI_WWW=<OpenWrt root>/www python3 tools/luci-preview.py
```

Then open `http://127.0.0.1:8090/cgi-bin/luci/admin/network/halfbridge`.

Checked in the preview (2026-12-18, LuCI of NijikaWrt, OpenWrt 25.12): the
status and lease tables from the state file; an unaligned subnet
(`203.0.113.9/29`) marked invalid; Save sends `uci set halfbridge main` with
the changed options; the status and lease tables stay after Save; Clear
Static Leases runs `halfbridge clear`; the three tabs; no console error.

## 4. Results at the First Commit (2026-12-18)

All groups passed on an x86-64 host with the ucode of a RemixWrt IIDX ONT
ImageBuilder root under `qemu-arm-static`. No test ran on a device for the
code of this repository; the C servers and the ucode modules ran on the two
units in their original projects ([FINDINGS.md](FINDINGS.md)).

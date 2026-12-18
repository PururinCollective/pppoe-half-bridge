# Use Reconfigure Configuration

This page is used to configure the live address update of PPPoE Half-Bridge:
`use-reconfigure` on the ONT, `allow-reconfigure` on the router. A new PPPoE
address or a new delegated IPv6 prefix reaches the router at once, and the
link of the port stays up.

The names follow the DHCP server and client of MikroTik RouterOS, the
reference of both ports: `use-reconfigure=yes` on a server,
`allow-reconfigure=yes` on a client.

## 1. Without and with Reconfigure

| | use-reconfigure off (default) | use-reconfigure on |
|---|---|---|
| PPPoE down | the link of the port goes off | the link stays on |
| PPPoE up, same address | the link goes on, the router asks again | nothing changes for the router |
| PPPoE up, new address | the link goes on, the router asks again | DHCPv4 FORCERENEW to the router: it renews at once |
| New delegated prefix | the router gets it at its next renewal (lease time) | DHCPv6 Reconfigure to the router: it renews at once |
| Router without the nonce or key | as off | the link goes off and on for IPv4; the prefix at the next renewal |

The link going off and on is the method that works with every router: the
router sees the link drop and asks for an address again. Some routers take
several seconds for it, and a link change can reset other state on the
router (PPP, VPN, routing protocol sessions). Reconfigure avoids it.

## 2. ONT Settings

```bash
halfbridge use-reconfigure on
```

or `uci set halfbridge.main.use_reconfigure=1; uci commit halfbridge`.

## 3. Router Settings

The router must ask for the nonce (DHCPv4) and the reconfigure key (DHCPv6).

**MikroTik RouterOS** (tested: RouterOS 7.25.3 CHR):

```
/ip dhcp-client set [find interface=ether1] allow-reconfigure=yes
/ipv6 dhcp-client set [find interface=ether1] allow-reconfigure=yes
```

**Other routers**: a DHCPv4 client needs FORCERENEW (RFC 3203) with the nonce
of RFC 6704 (option 145); a DHCPv6 client needs Reconfigure (RFC 8415
18.2.11) with the Reconfigure Accept option. Other clients were not tested.
A router that does not ask gets the method of the off column.

## 4. Protocol

### DHCPv4: FORCERENEW with the RFC 6704 nonce

1. The router sends option 145 (Forcerenew Nonce Protocol Capable) in its
   DHCPDISCOVER or DHCPREQUEST.
2. The ONT answers with option 145 in the DHCPOFFER, and with option 145 and
   option 90 (Authentication: protocol 3, algorithm 1 HMAC-MD5, replay
   detection method 0, type 1 and a 16-byte nonce) in each DHCPACK. The nonce
   of a router stays the same.
3. A DHCPDISCOVER without option 145 drops the nonce: the router does not
   accept FORCERENEW any more.
4. At a new PPPoE address the ONT sends a DHCPFORCERENEW as RouterOS does:
   unicast to the old address of the router, UDP port 68, `xid` 0, `ciaddr` the
   router, `siaddr` 198.51.100.1, options 53, 54 and 90 (type 2, the HMAC-MD5
   of the whole message with that field zero, the nonce as the key). It is
   sent at 0, 2 and 6 s until the router is heard.
5. The old address stays routed to the port while the FORCERENEW waits, so
   the FORCERENEW reaches the router and its renewal passes the reverse path
   check. The router renews the old address, gets a DHCPNAK and asks anew.
6. A router that has no lease of the new addresses after 8 s gets the link
   off for 4 s.

A FORCERENEW without authentication is not allowed (RFC 3203 section 4). A
router that did not ask for the nonce gets no FORCERENEW: the link goes off
and on for it. (The first RemixWrt port sent such a FORCERENEW unsigned;
pppoe-half-bridge does not.)

### DHCPv6: Reconfigure

1. The router sends Reconfigure Accept (option 20). The ONT answers with it
   in the Advertise, and in each Reply with Reconfigure Accept and the
   reconfigure key (option 11, type 1, the same key each time).
2. A Solicit or Request without Reconfigure Accept drops the key. A Renew or
   Rebind without it keeps the key: RouterOS sends the option in its Solicit
   only.
3. At a new prefix the ONT sends a Reconfigure from `fe80::1` to UDP port 546
   of the link-local address of the router: `xid` 0, Server Identifier,
   Client Identifier, Reconfigure Message (option 19, Renew), Authentication
   (option 11, HMAC-MD5 with the key). The C backend repeats it on the
   schedule of RFC 8415 18.3.11 (REC_TIMEOUT 2 s, doubled, REC_MAX_RC 8), the
   ucode backend at 0, 2 and 6 s.
4. The Renew of the router gets the new prefix, and the old one with lifetime
   0. A router that does not answer gets the new prefix at its next renewal.

### Replay detection

The replay counter starts from the clock (seconds << 20) and only grows, also
over a restart of the service and a reboot (RFC 8415 20.3). RouterOS as a
server sends 0 or 1 and does not grow it; a strict client wants a growing
value. The nonces, the keys and the counter are in the key file of the
backend, mode 600, in `/tmp/halfbridge`.

## 5. Timeline

```
 router                         ONT                               ISP
   |                             |  PPPoE session ends              |
   |          link stays on      |<---------------------------------|
   |                             |  PPPoE up, new 100.64.0.77       |
   |                             |<---------------------------------|
   |   FORCERENEW (HMAC-MD5)     |  old 100.64.0.3 routed to port   |
   |<----------------------------|  t = 0, 2, 6 s                   |
   |   DHCPREQUEST 100.64.0.3    |                                  |
   |---------------------------->|                                  |
   |   DHCPNAK                   |                                  |
   |<----------------------------|                                  |
   |   DHCPDISCOVER / REQUEST    |                                  |
   |---------------------------->|                                  |
   |   DHCPACK 100.64.0.77/32    |  old address unrouted            |
   |<----------------------------|                                  |
```

Measured with RouterOS 7.25.3 CHR as the client: the NAK, then the new address
in the same second, the new prefix in its pool and the old one gone; the link
was never off.

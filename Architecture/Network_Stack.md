# Network Stack

IPv4 and IPv6. The protocols are in the kernel (`Kernel/Source/Network/`); DHCP and
DNS are in userland.

```
Programs      I_libc sockets │ Linux programs (Compat/Linux)
              ───────────────┴──────────────────────────────
Kernel        Core/Syscall/Syscall_Socket.c
              TCP │ UDP │ ICMP │ IGMP │ ICMPv6
              IPv4 │ IPv6 ── loopback queue
              Route ── Interface ── Tun (/dev/net/tun)
              ARP │ NDP │ Ethernet (cards, TAP, bridges)
              Drivers/Module/NicManager.c
Modules       VirtIONet_Driver │ AIC8800_Driver │ WiFi_Driver
```

## Start-up

`network_stack_init()` runs in the last boot phase. It starts the layers in the
order given by their dependencies (`NetworkBuiltinDrivers.c`). They appear in
the device registry but are compiled into the kernel, not loaded as modules.
Without a network card there is no loopback either.

## Receiving

One CPU at a time runs `network_stack_receive()`, which reads frames from the
card and delivers queued loopback packets. If another CPU asks meanwhile, the
first one goes round again. It runs when

- a driver calls `platform.frames_waiting()` from its interrupt handler, which
  sets a flag and wakes an idle CPU. If no CPU is idle, the next system call or
  tick sees the flag;
- a timer tick or a socket call schedules it. This is all there is for a card
  without message interrupts and for Wi-Fi, and then a frame waits up to one tick
  (4 ms).

`VirtIONet` uses an interrupt for its receive queue. The handler switches further
interrupts off until the queue has been read, so a fast sender does not cause one
interrupt per frame. This took the answer time of a small request from 4–6 ms to
0.1 ms. TCP retransmission and IPv4 cleanup run every 60 ticks.

The Ethernet layer passes each frame to ARP, IPv4 or IPv6 through handlers they have
registered. The handler is told which interface the frame came in on. A frame
addressed to another machine goes to packet sockets and to the bridge, not to
the protocols.

## Interfaces and routes

`Interface.c` has a table of 16 interfaces.

| Index | Name | What it is |
|---|---|---|
| 1 | `lo` | The loopback. It has no entry in the table |
| 2 | `eth0` | The first network card. A Wi-Fi adapter comes before the others |
| 3 and up | `eth1`, … | Further cards, up to 8 in all |
| 3 and up | Chosen by the program | A tunnel or TAP made through `/dev/net/tun`, or a bridge |

**Ethernet interfaces.** A card, a TAP and a bridge are the same thing to the
protocols: a port in `Ethernet/Ethernet.c`, found by its interface index. ARP
keeps its entries for each interface apart.

`ethernet_main()` is `eth0`, or the bridge `eth0` belongs to. IGMP works on this
interface only.

`Route.c` has up to 256 IPv4 routes, the longest prefix first and then the
lowest metric. A route has an origin, which decides who removes it:

| Origin | Made by | Goes when |
|---|---|---|
| `ROUTE_CONNECTED` | An address on an interface that is up | The address or the interface goes |
| `ROUTE_CONFIGURED` | `ipv4_set_address()`, so the DHCP client. Metric 100 on the main interface, 100 + index on the others | The next configuration comes |
| `ROUTE_USER` | A program, through netlink or `SIOCADDRT` | The program removes it, or the interface goes |

`ipv4_find_way()` answers which interface and next hop a packet takes, and
`ipv4_source_on()` which address it starts from. TCP takes its segment size from
the MTU of that interface.

**Strict hosts.** A packet is accepted only if its destination is an address of
the interface it came in on (`ipv4_is_for_interface()`). Linux is less strict.
Here a machine on the local network cannot reach the address of a tunnel, unless
forwarding is on.

**Binding to an interface.** `SO_BINDTODEVICE` and `SO_BINDTOIFINDEX` limit a
socket to one interface, for sending and for receiving. Two sockets may use the
same port on different interfaces. VPN programs need this so that their own
packets do not go into the tunnel.

**Tunnels.** `Tun.c` is `/dev/net/tun`. Opening an interface needs
`CAP_NET_ADMIN`. The interface exists as long as the descriptor, unless
`TUNSETPERSIST` was used. Then it stays without a carrier until a program opens
it again by name (root, or the user set with `TUNSETOWNER`) or `ip link del`
removes it.

- A packet the program writes is put in a queue (`ipv4_receive_later()`) and
  handled by the next poll. Reassembly and TCP rely on being called from one
  place at a time, so a write must not enter the stack directly.
- Up to 500 packets wait for the program to read them; more are dropped.
- Writing 0 bytes gives `EINVAL` when the interface is up and `EIO` when it is
  down. wireguard-go asks for the state this way.
- The firewall applies to tunnels too.

**TAP.** With `IFF_TAP` the same device carries Ethernet frames of up to 1518
bytes instead of IP packets. Virtual machines use this.

**Bridges.** `ip link add br0 type bridge` makes one, `ip link set eth1 master
br0` adds a port. A bridge remembers up to 1024 addresses for 300 seconds
(`Ethernet/BridgeTable.c`) and sends a frame for an unknown address to every
port.

- An interface that joins a bridge loses its address and routes.
- The bridge takes the hardware address of its first card, unless one was set.
  When `eth0` joins, the DHCP client therefore gets the same lease again, on the
  bridge.
- Wi-Fi adapters are refused: an access point does not accept frames from other
  hardware addresses.
- There is no spanning tree. Two bridges connected twice make a loop.

**Changing the configuration.** Linux programs use netlink (`RTM_NEWADDR`,
`RTM_NEWROUTE`, `RTM_SETLINK` and their opposites) or the `SIOCSIF*` calls, both
in `Compat/Linux/Linux_NetIf.c`. Debian's `ip`, `wg` and `wireguard-go` run
unchanged. A netlink socket that joined the groups for links or IPv4 addresses
is told about every change (`interface_set_observer()`); there are no messages
about routes.

The address and the state of the main interface belong to the DHCP client.
Changing them answers `EOPNOTSUPP`. On the other cards an address set by hand
wins: the DHCP client leaves the card alone until the address is removed.

**Not there:** policy routing (`ip rule`) and VLANs.

## Forwarding and sharing the connection

`Forward.c` passes IPv4 packets for other machines on. It is off by default. Two
things switch it on:

- A program writes `1` to `/proc/sys/net/ipv4/ip_forward` (needs
  `CAP_NET_ADMIN`). Packets keep their addresses.
- An interface is shared. This is the field `shared` of `firewall_state_t`, the
  line `share eth0` in `/home/.firewall.conf`, and the switch "Internet sharing"
  in the settings. Packets that leave through this interface get its address
  (NAT). Reading `ip_forward` then gives `1` as well.

`ipv4_receive()` puts fragments together first, because only the first one has
the ports. `forward_takes()` then says whether the packet is dealt with.

- **Flows.** Up to 8192 are remembered, each found from both directions. An open
  TCP connection is kept for 2 hours 4 minutes without a packet, UDP for 3
  minutes, a ping for 1 minute. When the table is full, the oldest flow that is
  not an open TCP connection goes.
- **Ports.** NAT uses 16384 to 32767. Our own sockets choose theirs from 32768
  up, so an answer belongs to one or the other.
- **Changed packets.** Checksums are corrected by the difference, not computed
  again. A packet that was damaged on the way stays recognisable.
- **ICMP errors** carry the start of the packet they are about. Its addresses are
  changed back too; path MTU discovery through NAT needs this.
- **Refused**: a sender address that is not reached through the interface the
  packet came in on, and broadcasts of another network.
- **Answers to the sender**: "time exceeded", "no route", and "too big" with the
  MTU if the packet must not be split. Otherwise it is split.
- **Firewall.** A new connection from the main or the shared interface needs a
  rule, like one to this computer. One from the other interfaces is allowed
  unless a rule for leaving traffic denies it.
- The packet is changed in a copy (`g_copy`). One buffer is enough, because only
  one CPU at a time receives.

There is no DHCP server for the machines behind us and no port forwarding from
outside. IPv6 is not forwarded. Programs cannot set up NAT through `iptables` or
`nft`; there is no netfilter.

## IPv4

- **Fragments.** A payload over 1480 bytes is sent in fragments, up to the IPv4
  limit of 65515 bytes. Sixteen datagrams can be reassembled at a time; one that
  is not complete after 30 seconds is dropped. With "don't fragment" set the
  sender gets `EMSGSIZE`.
- **Multicast.** A socket joins a group with `IP_ADD_MEMBERSHIP`; IGMPv2
  (`IGMP/IGMP.c`) tells the router. There are 64 groups. A TTL of 0 keeps a
  packet on the machine.
- **ICMP errors** are passed to TCP and UDP and reach the program as the socket's
  error.
- **Unknown neighbours.** Sending never waits for ARP. `ARP.c` keeps up to 48
  packets per neighbour until the answer comes, and asks three times, one second
  apart. After that TCP and UDP get `EHOSTUNREACH`.

## IPv6

**Addresses are numbers.** TCP, UDP and the socket table were written for 32-bit
addresses. An IPv6 address is therefore looked up in a table
(`IPv6/NetAddress.c`) and replaced by a 32-bit number from the unused IPv4 class
E range, `0xF0000000` and up. Only the IP layer and the code that reads and
writes a `sockaddr_in6` see the 16 bytes.

| Number | Meaning |
|---|---|
| `NET_ANY_V6` | `::`, IPv6 only |
| `NET_ANY_DUAL` | `::`, accepts IPv4 too |
| `NET_LOOPBACK_V6` | `::1` |
| bit 27 set | A multicast address |

Rules that follow from this:

- Compare a bound address with `net_address_accepts()` or
  `net_address_overlaps()`, not with `== 0`.
- An IPv4 packet or `sockaddr_in` with a class E address is refused, because it
  would be taken for one of these numbers.
- The table has 8192 entries. When it is full, the entry unused for longest goes,
  unless a connection or a bound UDP socket still refers to it
  (`tcp_uses_address()`, `udp_uses_address()`, `raw_uses_address()`). Do not store a number anywhere
  else for long.

**Link-local addresses.** `fe80::1` on `eth0` and `fe80::1` on `eth1` are two
machines. Inside the stack the bytes 2 and 3 of such an address, and of a group
with interface or link range (`ff01::`, `ff02::`), hold the index of the
interface. Each pair of address and interface so has its own number, and TCP and
UDP need not know about it.

- `net_address_intern_on()` puts the index in, `net_address_get()` leaves it out.
  Code outside `Network/IPv6/` uses only these two. `sin6_scope_id` comes from
  `net_address_interface()`.
- The functions ending in `_scoped` show the inner form. It must never reach a
  packet or a program.
- Without `sin6_scope_id` the interface the socket is bound to is meant, or the
  main one. Linux refuses `connect()` in that case.

**Interfaces.** Every interface has its own addresses, neighbours, routers and
MTU. `ipv6_follow()` compares the state of an interface with what IPv6 knows of
it; `Interface.c` calls it after a change and a timer once a second. Ethernet
interfaces (cards, TAPs, bridges) configure themselves. A tunnel has only the
addresses a program gives it, unlike on Linux, where it also gets a link-local
one. When an interface goes down its IPv6 addresses and routes go, as on Linux.
Below an MTU of 1280 there is no IPv6 on it.

**Routes.** `ipv6_route_find()` asks three places and takes the longest prefix,
then the lowest metric: `Route6.c` has the routes programs made (up to 64),
`IPv6.c` the networks of addresses set by hand, `NDP.c` what routers announced.
Announced routes have metric 256 and 1024, plus the interface index if it is not
the main one, so the first card stays the way out.

**Configuration.** `IPv6/NDP.c` asks for routers when the link comes up and
takes the prefix, the router, the MTU and the DNS servers from the answer. The
link-local address comes from the MAC address. Every other address ends in a
random number made at link-up, so a site cannot recognise the machine by its
MAC address. An address is used one second after the check for duplicates; on a
conflict a new random number is made. There is no DHCPv6 and no redirect
handling. Programs add addresses and routes through netlink (`ip -6 addr`,
`ip -6 route`), on the main interface too. Netlink sockets are not told about
changes of IPv6 addresses.

**Sending.** While a neighbour's MAC address is unknown up to four packets wait
for it. After three unanswered requests the program gets `EHOSTUNREACH`. With no
route `connect()` fails at once with `ENETUNREACH`; glibc uses that to put IPv4
addresses first. A "packet too big" message lowers the MTU for that address.

A `SOCK_STREAM` or `SOCK_DGRAM` socket of family `AF_INET6` accepts IPv4 as
`::ffff:a.b.c.d` unless `IPV6_V6ONLY` is set. The native system calls and
`I_libc` have IPv4 only.

Error numbers inside the stack are in `NetworkErrors.h` and equal Linux's.

## Loopback

Packets for 127.0.0.0/8 or the machine's own address go into a queue of up to
2048 packets instead of to the card. They are delivered later, not
immediately, because TCP sends while it holds its lock. A packet from the
network that claims a 127.x source is dropped.

A process in its own network namespace has only a loopback. The kernel gives the
namespace one address in 127.240.0.0/12. A socket made there carries it in
`private_loopback`: every local address becomes this one, everything else
answers `ENETUNREACH`, and programs still see 127.0.0.1. Nobody outside can
reach that range, and a listener on "any address" does not accept it
(`net_address_accepts()`), so services outside are out of reach from inside.
Raw and packet sockets are refused there.

## TCP

`TCP/TCP.c`: 1024 connections, 1460-byte segments, receive buffers from 64 KiB
to 1 MiB with window scaling, out-of-order reassembly, fast retransmit after
three duplicate ACKs, selective acknowledgement (SACK), and up to 8 retransmissions
with back-off. The congestion window follows CUBIC. A listener's queue has the
length passed to `listen()`.

**Closing.** Closing a socket that still has unread data sends a reset, and so
does data that arrives for a connection no program holds any more. Otherwise the
other side would go on sending to nobody. A reset that arrives after the other
side had finished gives `EPIPE` for a write and end of file for a read; at any
other time it gives `ECONNRESET`.

**Before `accept()`.** A connection that the other side closes or resets while it
waits in the listener's queue stays there. `accept()` returns it, and the program
reads the data that came before the end. `getpeername()` on a connection that is
closed answers `ENOTCONN`, also while there is data left to read; TLS libraries
use that to tell the two cases apart.

Urgent data is not supported: `MSG_OOB` answers `EOPNOTSUPP`, and
`SO_OOBINLINE` is remembered without effect.

## Sockets

There are 1024 sockets. A socket belongs to every process that holds a
descriptor for it, not to the one that created it:

- `fork()` gives the child the parent's sockets.
- Passing a descriptor over an AF_UNIX socket adds the receiver.
- The connection closes when the last holder closes it.

Wine depends on this: its server creates each socket and passes it to the
program. Binding to port 0 chooses a free port at once, so `getsockname()`
reports it right away.

Options are in `Core/Syscall/Syscall_SocketOptions.c`. An option that is not
supported returns `ENOPROTOOPT`; it is never accepted and ignored.

**Waiting.** `connect()` on a blocking socket waits until the connection is made
or refused. `SO_RCVTIMEO` and `SO_SNDTIMEO` limit the wait, and a call that ends
that way is not restarted after a signal. `SO_LINGER` makes `close()` wait. For
Linux programs this is `linux_socket_wait()` in `Syscall_LinuxCompat.c`, which
AF_UNIX sockets share.

Linux programs also get `/proc/net/route`, `/proc/net/dev`, `/proc/net/tcp`,
`/proc/net/tcp6`, `/proc/net/if_inet6`, the `SIOCGIF*` calls and a
`NETLINK_ROUTE` socket (`Compat/Linux/Linux_NetIf.c`).

A non-blocking TCP `connect()` always answers `EINPROGRESS`, also when loopback
has connected already. Linux does the same, and Chromium for Windows (Steam)
waits for ever if the answer is 0.

## Raw, ping and packet sockets

`RawSocket.c` keeps these apart from TCP and UDP. Each has its own queue, limited
by `SO_RCVBUF`.

| Socket | Who | Receives |
|---|---|---|
| `SOCK_DGRAM` with ICMP or ICMPv6 ("ping") | Everyone | Echo replies with its own identifier. The kernel sets the identifier and the checksum |
| `SOCK_RAW` over IPv4 | root | Every packet of the protocol, with an IPv4 header the kernel writes again after reassembly (options and identification are lost) |
| `SOCK_RAW` over IPv6 | root | The payload without the header |
| `AF_PACKET` | root | Ethernet frames, or the payload with `SOCK_DGRAM`. Frames the machine sends are seen with `ETH_P_ALL` |

- `ICMP_FILTER`, `ICMPV6_FILTER`, `IP_HDRINCL`, `IPV6_CHECKSUM` and
  `SO_ATTACH_FILTER` work. Filters are classic BPF, run by
  `Core/Hardening/ClassicBpf.c`, which seccomp uses too.
- A header given with `IP_HDRINCL` may not have options or be a fragment.
- There are no packet rings (`PACKET_RX_RING`), so libpcap 1.10 and later do not
  work, and promiscuous mode is refused.
- Packet sockets see a frame before the firewall does; the others after it.

## Firewall

`Firewall.c` decides at three places: `ip_dispatch()` for arriving packets, after
reassembly, TCP connect and UDP send for our own, and `Forward.c` for the first
packet of a forwarded connection.

- **Arriving**: a new TCP connection or a UDP datagram nobody asked for needs a
  rule that allows it. Otherwise it is dropped without an answer. The firewall is
  on by default and has no rules.
- **Answers** are recognised without a rule. For TCP only the first packet (SYN)
  is checked. For UDP the kernel remembers for three minutes where each local
  port has sent to. After a broadcast or multicast, anyone may answer from the
  port it was sent to; DHCP and mDNS need this.
- **Leaving**: allowed unless a rule denies it. The program gets `EPERM`.
- Loopback, ICMP and IGMP are never blocked.

There are up to 64 rules and the first that fits decides. The rules are kept in
`/home/.firewall.conf`, which only root can read. loginui loads it at start; if
a line is wrong, the lines before it are used.

```
enabled yes
share eth0
allow in tcp 22
allow in udp 5000-5010 from 192.168.1.0/24
deny out any any to 2001:db8::/32
```

The settings application switches it, shares the connection of the main
interface and opens single ports, through loginui's
broker. System calls: `SYSCALL_FIREWALL_GET` (everyone) and
`SYSCALL_FIREWALL_SET` (root). `Userland/API/Source/Firewall.c` reads and writes
the file.

## Address configuration

`com.ImplusOS.dhcpclient` is the first program init starts. The kernel gives it
three calls:

| Call | Purpose |
|---|---|
| `SYSCALL_NET_GET_LINK` | For one card: interface, link state, MAC address, current address, and a counter that rises each time the link comes up or the card joins or leaves a bridge |
| `SYSCALL_NET_SET_IPV4` | Sets address, mask and gateway of one interface |
| `SYSCALL_UDP_SEND_FROM` | Sends from 0.0.0.0 through one interface |

It has a separate lease for each card. Replies are told apart by the transaction
number and the hardware address.

It starts again when the link counter changes, for example after joining a
Wi-Fi network. It writes:

| File | Contents |
|---|---|
| `/etc/resolv.conf` | DNS servers: those from all leases, the main card first, then those from IPv6 router advertisements (`/proc/net/ipv6_dns`) |
| `/etc/hosts` | The machine's own name |
| `/run/dhcp/lease`, `/run/dhcp/<interface>` | The lease of the first card, and of the others |

Until it has an answer, the address is the static one in `Config.h`, which fits
QEMU's user network.

## Names and TLS

- Native programs call `getaddrinfo()`. `libc/I_libc/Source/src/resolv.c` asks
  the server in `/etc/resolv.conf`.
- Linux programs use glibc's resolver and the same file.
- `Library/Source/Crypto/` has the parts of TLS 1.3 (records, key schedule,
  X.509) but no complete TLS client. Browsers bring their own.

## Wi-Fi

A NIC driver may fill in the `wifi_*` functions of `driver_nic_t`. Programs use
`Userland/API/Source/WiFi.h`, and the taskbar has a panel for it.

| Driver | State |
|---|---|
| AIC8800 (USB) | Supported. Needs its firmware from `/Kernel/Driver/Firmware/AIC8800/` |
| WiFi (PCI) | Finds the adapter and says in the kernel log that it cannot start it. There is no code yet to load a PCI adapter's firmware |

### Security of a Wi-Fi connection

The AIC8800 firmware sends and encrypts frames. The driver does everything that
needs the password. `aic_wpa_choose()` picks the method from what the access
point announces, the best one first:

| Method | Key management | Management frames protected |
|---|---|---|
| WPA3 (SAE) | 8 | Always |
| WPA2 | 2 | Only if the access point requires it |
| WPA2 with SHA-256 | 6 | Always |

Networks without a password work. WEP, WPA1 alone and WPA3-Enterprise do not.

| File | Role |
|---|---|
| `AIC8800_P256.c` | Arithmetic on the P-256 curve (SAE group 19) |
| `AIC8800_Sae.c` | The SAE exchange: two commit and two confirm frames |
| `AIC8800_Wpa.c` | Choice of the method, and the key handshakes |
| `AIC8800_Crypto.c` | Hashes, AES, key derivation |

- **SAE is computed by the driver, not by the firmware.** The firmware asks with
  `SM_EXTERNAL_AUTH_IND`. The driver sends the authentication frames itself with
  `aic_tx_mgmt()` and reports the result with `SM_EXTERNAL_AUTH_RSP`.
- **The time must not depend on the password.** The curve code has no branches or
  table lookups that depend on secrets, and "hunting and pecking" always does its
  40 rounds. Someone who can measure the time could otherwise guess the password.
  Hash-to-element is used when the access point offers it.
- **WPA3 never falls back to WPA2.** If an access point announces both and SAE
  fails, the connection fails. Otherwise an attacker could break SAE on purpose
  and then attack the WPA2 handshake.
- **The announcement is checked again.** The driver keeps the security elements
  of the beacon and compares them with the copy in message 3 of the handshake,
  which is protected. A difference means that somebody changed the beacon.
- Random numbers come from the kernel through `platform.random_bytes()`. The
  driver refuses to load on a kernel without it.

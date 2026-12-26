# Network Stack

IPv4 and IPv6. The protocols are in the kernel (`Kernel/Source/Network/`); DHCP and
DNS are in userland.

```
Programs      I_libc sockets │ Linux programs (Compat/Linux)
              ───────────────┴──────────────────────────────
Kernel        Core/Syscall/Syscall_Socket.c
              TCP │ UDP │ ICMP │ IGMP │ ICMPv6
              IPv4 │ IPv6 ── loopback queue
              ARP │ NDP │ Ethernet
              Drivers/Module/NicManager.c
Modules       VirtIONet_Driver │ AIC8800_Driver │ WiFi_Driver
```

## Start-up

`network_stack_init()` runs in the last boot phase. It starts the layers in the
order given by their dependencies (`NetworkBuiltinDrivers.c`). They appear in
the device registry but are compiled into the kernel, not loaded as modules.
Without a network card there is no loopback either.

## Receiving

The stack polls. A timer tick or a socket call schedules a poll, and one CPU at
a time runs `network_stack_receive()`, which reads frames from the card and
delivers queued loopback packets. If another CPU asks meanwhile, the first one
goes round again. TCP retransmission and IPv4 cleanup run every 60 ticks.

The Ethernet layer passes each frame to ARP, IPv4 or IPv6 through handlers they have
registered.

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

**Configuration.** `IPv6/NDP.c` asks for routers when the link comes up and
takes the prefix, the router, the MTU and the DNS servers from the answer. The
link-local address comes from the MAC address. Every other address ends in a
random number made at link-up, so a site cannot recognise the machine by its
MAC address. An address is used one second after the check for duplicates; on a
conflict a new random number is made. There is no DHCPv6 and no redirect
handling.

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

Linux programs also get `/proc/net/route`, `/proc/net/tcp`, `/proc/net/tcp6`,
`/proc/net/if_inet6`, the `SIOCGIF*`
calls and a read-only `NETLINK_ROUTE` socket (`Compat/Linux/Linux_NetIf.c`).
They see two interfaces, `lo` and `eth0`.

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

`Firewall.c` decides at two places: `ip_dispatch()` for arriving packets, after
reassembly, and TCP connect and UDP send for our own.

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
allow in tcp 22
allow in udp 5000-5010 from 192.168.1.0/24
deny out any any to 2001:db8::/32
```

The settings application switches it and opens single ports, through loginui's
broker. System calls: `SYSCALL_FIREWALL_GET` (everyone) and
`SYSCALL_FIREWALL_SET` (root). `Userland/API/Source/Firewall.c` reads and writes
the file.

## Address configuration

`com.ImplusOS.dhcpclient` is the first program init starts. The kernel gives it
three calls:

| Call | Purpose |
|---|---|
| `SYSCALL_NET_GET_LINK` | Link state, MAC address, current address, and a counter that rises each time the link comes up |
| `SYSCALL_NET_SET_IPV4` | Sets address, mask and gateway |
| `SYSCALL_UDP_SEND_FROM` | Sends from 0.0.0.0 |

It starts again when the link counter changes, for example after joining a
Wi-Fi network. It writes:

| File | Contents |
|---|---|
| `/etc/resolv.conf` | DNS servers: the one from DHCP, then those from IPv6 router advertisements (`/proc/net/ipv6_dns`) |
| `/etc/hosts` | The machine's own name |
| `/run/dhcp/` | The lease |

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

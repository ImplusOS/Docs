# Network Stack

IPv4 only. The protocols are in the kernel (`Kernel/Source/Network/`); DHCP and
DNS are in userland.

```
Programs      I_libc sockets │ Linux programs (Compat/Linux)
              ───────────────┴──────────────────────────────
Kernel        Core/Syscall/Syscall_Socket.c
              TCP │ UDP │ ICMP
              IPv4 ── loopback queue
              ARP │ Ethernet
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

The Ethernet layer passes each frame to ARP or IPv4 through handlers they have
registered.

## Loopback

Packets for 127.0.0.0/8 or the machine's own address go into a queue of up to
2048 packets instead of to the card. They are delivered later, not
immediately, because TCP sends while it holds its lock. A packet from the
network that claims a 127.x source is dropped.

## TCP

`TCP/TCP.c`: 1024 connections, 1460-byte segments, receive buffers from 64 KiB
to 1 MiB with window scaling, out-of-order reassembly, fast retransmit after
three duplicate ACKs, and up to 8 retransmissions with back-off.

## Sockets

There are 1024 sockets. A socket belongs to every process that holds a
descriptor for it, not to the one that created it:

- `fork()` gives the child the parent's sockets.
- Passing a descriptor over an AF_UNIX socket adds the receiver.
- The connection closes when the last holder closes it.

Wine depends on this: its server creates each socket and passes it to the
program. Binding to port 0 chooses a free port at once, so `getsockname()`
reports it right away.

Linux programs also get `/proc/net/route`, `/proc/net/tcp`, the `SIOCGIF*`
calls and a read-only `NETLINK_ROUTE` socket (`Compat/Linux/Linux_NetIf.c`).
They see two interfaces, `lo` and `eth0`.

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
| `/etc/resolv.conf` | DNS server |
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
`Userland/API/Source/WiFi.h`, and the taskbar has a panel for it. The AIC8800
driver needs its firmware from `/Kernel/Driver/Firmware/AIC8800/`.

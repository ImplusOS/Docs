# Network Stack — ImplusOS

*Last reviewed: 2026-12-12 (loopback, §4.1; `bind()` to port 0, §5; earlier: DHCP
moved to userland, §6; post phase P5 of `Docs/Others/TODO_OS_Refactor.md`).*

## 1. Layers and where they live

```
Kernel/Source/Network/
├── ethernet/Ethernet.c   -- frame tx/rx, ethertype dispatch to registered handlers
├── arp/ARP.c              -- address resolution, depends on Ethernet
├── ipv4.c                 -- IP layer, depends on Ethernet + ARP
├── icmp/ICMP.c            -- depends on IPv4
├── udp/UDP.c               -- depends on IPv4
├── tcp/TCP.c               -- depends on IPv4
└── network_main.c          -- boot-time init order, per-tick polling, link generation
```

Address configuration is not in the kernel: the stack starts on the static
`OS_CONFIG_NET_IPV4_*` address, and the DHCP client is the userland service
`com.ImplusOS.dhcpclient` (§6).

`network_stack_init()` (`Kernel/Source/Network/network_main.c`) brings these up in
strict dependency order:

```c
ethernet_init();
arp_init(local_ip, netmask, gateway);
ipv4_init(local_ip, netmask, gateway);
udp_init();
tcp_init();
icmp_init();
```

This call order — and every cross-layer call inside `Kernel/Network` itself
(e.g. `ARP.c` calling `ethernet_send()`, `UDP.c` calling `ipv4_send()`)
— is **unchanged by this refactor** and remains ordinary,
direct C function calls. See §3 for why.

## 2. DeviceRegistry visibility: `NetworkBuiltinDrivers.c`

`Docs/Others/TODO_OS_Refactor.md`'s original phase-P5 plan asked for each
protocol layer to become an individually loadable `.ELF` module (like
`FAT32_Driver.ELF`), the same way `Docs/Others/TODO_OS_Refactor.md` phase P1
did for storage/USB/audio drivers. Implementing that literally turned out to
require rewriting essentially all of `Kernel/Network`'s cross-layer calls in
one connected change (§3 explains why an incremental, one-layer-at-a-time
migration — the approach that worked well for FAT32/ISO9660/exFAT — isn't
available here). The approach actually taken is a **hybrid**, decided with
the project owner mid-implementation:

`Kernel/Source/Drivers/Module/NetworkBuiltinDrivers.c` registers each layer into
`DeviceRegistry` under `DEVICE_TYPE_NET_PROTOCOL`, by its own name
(`"Ethernet_Driver"`, `"ARP_Driver"`, ...), with a **real, callable vtable**
built from that layer's actual public API — not a placeholder:

```c
typedef struct {
    bool     (*init)(void);
    bool     (*is_ready)(void);
    bool     (*send)(uint16_t ether_type, const uint8_t dst_mac[ETHERNET_ADDR_LEN],
                     const void *payload, uint16_t payload_len);
    bool     (*register_handler)(uint16_t ether_type, ethernet_type_handler_t handler);
    const char *deps[4];
} ethernet_builtin_driver_t;

static const ethernet_builtin_driver_t g_ethernet_driver = {
    .init = ethernet_init_void,
    .is_ready = ethernet_is_ready,
    .send = ethernet_send,
    .register_handler = ethernet_register_handler,
    .deps = { NULL },
};
```

...one such struct per layer (`arp_builtin_driver_t`, `ipv4_builtin_driver_t`,
`icmp_builtin_driver_t`, `udp_builtin_driver_t`, `tcp_builtin_driver_t`),
each with `deps[]` recording that layer's *actual*
dependencies as found in `Kernel/Network`'s real `#include` graph:

| Driver name | `deps[]` |
|---|---|
| `Ethernet_Driver` | *(none)* |
| `ARP_Driver` | `Ethernet_Driver` |
| `IPv4_Driver` | `Ethernet_Driver`, `ARP_Driver` |
| `ICMP_Driver` | `IPv4_Driver` |
| `UDP_Driver` | `IPv4_Driver` |
| `TCP_Driver` | `IPv4_Driver` |

`network_builtin_drivers_register()` is called from `kernel_main.c` right
after `network_stack_init()`, registry-visibility only — it never calls any
`*_init()` function itself and never changes when or whether one runs.

## 3. Why not genuine individual `.ELF` modules (yet)

A real loadable driver module is a separately linked, position-independent
`.ELF` that only reaches the rest of the kernel through the `driver_binary_t`
vtable handed to its `driver_module_init()` — see `Docs/Architecture/
Driver_Module_Guide.md`. Every one of `Kernel/Network`'s ~3200 lines currently
reaches its dependencies as ordinary extern C function calls compiled
directly into the kernel binary (`ARP.c` calls `ethernet_send()`, `ipv4.c`
calls `ethernet_send()` *and* `arp_resolve()`, `UDP.c` calls `ipv4_send()`,
and so on). Converting even the lowest layer
(`Ethernet`) into a real separate module would require:

1. Ethernet.c itself becoming `-fPIC`, redirecting every kernel-resident call
   it makes (`memcpy`, `timer_ticks()`, the NIC-manager calls, ...) through
   the `driver_binary_t` vtable — the same macro-redirection pattern
   `Kernel/Source/Drivers/FileSystem/FAT32/FAT32_Main.c` already uses under
   `#ifdef IMPLUS_DRIVER_MODULE`.
2. Every caller of `ethernet_send()`/`ethernet_init()`/etc. (`ARP.c`,
   `ipv4.c`) switching from an extern declaration to a
   `driver_manager_find(DEVICE_TYPE_NET_PROTOCOL, "Ethernet_Driver.ELF")`
   lookup, since the symbol no longer exists in the kernel's own link once
   Ethernet.c moves out of the kernel's `OBJS` list.

Step 2 cascades: IPv4 depends on Ethernet *and* ARP, so converting Ethernet
alone forces ARP's callers to also switch, which forces IPv4's callers to
switch, and so on — there is no independently-movable "first category" the
way `FileSystem/FAT32` was independently movable from `FileSystem/ISO9660`
during phase P1. Doing this safely means rewriting the call convention across
essentially the whole stack in one connected change, which was judged too
high-risk to do blind: this repository's regression testing for a change
like this is a QEMU boot smoke test (does the kernel reach steady state
without panicking), which cannot detect a DHCP lease that silently stops
being acquired, a TCP retransmit timer that silently stops firing, or similar
behavioral regressions confined to network traffic.

The hybrid in §2 is the result of that judgment call: it satisfies the
"individually named, individually inspectable driver per protocol layer"
part of the original request today, at effectively zero behavioral risk,
while leaving the vtables and `deps[]` in place as the concrete starting
point for a genuine incremental migration (or a full one, done carefully and
tested with real network traffic — DHCP lease acquisition, a sustained TCP
transfer — rather than a boot-only smoke test) in the future.

## 4. Runtime network flow (unchanged by this refactor)

```c
void network_stack_on_timer_tick(void) {
    driver_manager_nic_schedule_poll();     /* let the NIC driver queue RX/TX work */

    if (++g_timer_ticks_for_aging >= 60u) { /* ~4x/sec at 250Hz */
        ipv4_process_timer();               /* fragment reassembly aging */
        tcp_process_timer();                /* retransmit / keepalive timers */
    }

    if (link_up && !g_link_was_up) {
        g_link_generation++;                /* fresh link: the DHCP client restarts */
    }
}
```

The link generation counts link-up transitions of the active NIC, whether it
is a wired VirtIO-Net device or a Wi-Fi association completing; the DHCP
client watches it (§6).

### 4.1 Loopback

A packet for 127.0.0.0/8 or for the machine's own address never reaches the
NIC (`ipv4_is_loopback()`, `Network/ipv4.c`). `ipv4_send_from()` copies it
into a queue (at most 2048 packets; past that they are dropped, and TCP sends
them again), and `ipv4_loopback_deliver()` hands the queue to the same
protocol handlers a received packet goes to. It is queued and not delivered
on the spot because TCP sends with its table locked.

- The queue is worked off by the network poll, inside the same
  one-CPU-at-a-time section as the NIC's receive path.
  `network_stack_poll_due()` is true while anything waits, and
  `network_stack_deliver_loopback()` is called right after the socket calls
  that send (`connect`, `send`, `sendto`, `recv` for its window update,
  `shutdown`), so a local round trip does not wait for a tick. `close()` does
  not call it, since it also runs while a process is torn down: that FIN goes
  with the next system call or tick.
- The source address of a packet for 127.x is 127.0.0.1, for our own address
  that address (`ipv4_source_for()`). A packet from the wire that claims a
  127.x source is dropped (RFC 1122 3.2.1.3).
- `bind()` to 127.0.0.1 is remembered for `getsockname()` only: such a
  listener still accepts connections from the network.
- The stack, loopback included, starts with the NIC driver. Without a NIC
  there is no loopback either.

Until 2026-12 there was no loopback: packets for 127.0.0.1 went to the
gateway. The Steam client is two programs that talk through
`ws://127.0.0.1:<port>/`.

The `listen()` backlog counts only connections nobody has accepted yet. It
used to count every live connection of the listener, so a server with a
backlog of 5 never had more than 5 clients.

## 5. Sockets: who may use one

`Kernel/Source/Core/syscall/Syscall_Socket.c` holds the AF_INET socket table
(1024 slots; see `Syscall_Socket.h` for the two descriptor ranges). A socket
is not owned by one process. It records the set of processes holding a
descriptor for it (`kernel_socket_t.holders`, one bit per pid), and any of
them may use it:

- `socket()` / `accept()`: the caller is the only holder.
- `fork()`: the child holds everything the parent holds
  (`syscall_socket_fork_inherit()`, called from `process_fork()` beside the
  file and AF_UNIX tables).
- SCM_RIGHTS over an AF_UNIX socket (`IPC/UnixSocket.c`, kind
  `USOCK_PASS_INET`): the sender must hold the socket. While the message is
  queued, the socket's `inflight` count keeps it alive. The receiver becomes
  a holder when it reads the message (`syscall_socket_pass_capture()` /
  `_adopt()` / `_release()`).
- `close()` and process exit drop only the caller's hold. The TCP connection
  is closed, or the UDP port unbound, when the last hold goes and nothing is
  in flight.

A Linux-ABI process holds a socket once, however many of its own descriptor
numbers name it: `Compat/Linux/Linux_FdTable.c` calls the backend's close
only for the last of them.

Until 2026-11, each socket had a single `owner_pid` that every call had to
match. A forked child could not use an inherited socket, and SCM_RIGHTS could
not carry one. Wine needs both: wineserver creates every Windows socket,
binds and connects it itself, and hands the program the descriptor for
send/recv/setsockopt.

UDP port bindings live in the UDP layer's user-binding table
(`udp_user_bind()` and friends, whose key parameter is still named
`owner_pid`). A socket's binding is filed under a per-socket key
(`socket_udp_key()`, negative), not under a pid. So the binding survives the
binding process's exit while another holder remains, and
`udp_user_release_all(pid)` at exit only sweeps the per-pid bindings that the
native UDP syscalls create.

`bind()` to port 0 means "any free port", as on Linux:

- A UDP socket gets an ephemeral port immediately.
- A TCP socket gets one immediately as well, from 32768-49151, so that
  `getsockname()` can report it before `listen()`. It used to wait for
  `connect()` or `listen()`; wineserver asks in between and remembers the
  answer, and Steam, which finds a free port that way, was told port 0.
- `listen()` on a socket that was never bound picks a port as well, and
  `connect()` on one takes a port from 49152 up.

## 6. Address configuration: `com.ImplusOS.dhcpclient`

DHCP (RFC 2131) is a userland service, `Userland/Application/com.ImplusOS.dhcpclient`,
which init (`Userland/Source/Userland.c`) starts first. The kernel offers it
generic primitives only:

| Syscall | What |
|---|---|
| `SYSCALL_NET_GET_LINK` (282) | link up/down, the link generation, the MAC address, the current IPv4 configuration (`network_link_info_t`, `Network/network_main.h`) |
| `SYSCALL_NET_SET_IPV4` (283) | set address, netmask, gateway (`ipv4_set_address()`) |
| `SYSCALL_UDP_SEND_FROM` (284) | a UDP send whose source is the configured address or 0.0.0.0; the IPv4 layer takes 0.0.0.0 only towards 255.255.255.255 |

plus the ordinary `SYSCALL_UDP_BIND`/`UDP_RECV` on port 68. The client restarts
with a DISCOVER whenever the link generation moves, retries every 2 s until a
server answers, asks for netmask, router, DNS, domain, broadcast, lease and
renewal times (option 55 -- macOS's bootpd sends nothing it is not asked for),
renews at T1 by a unicast REQUEST, and starts over when the lease expires.
On an ACK it applies the lease and writes:

- `/etc/resolv.conf` -- `nameserver` (DHCP's, else the router), what glibc
  and I_libc's resolver (`libc/I_libc/Source/src/resolv.c`) read;
- `/etc/hosts` -- `implusos` on the leased address;
- `/run/dhcp/lease` -- `address=`, `netmask=`, `gateway=`, `dns=`, `server=`,
  `lease=` (`net_get_dhcp_dns_server()` in `Userland/Source/Syscalls.c` reads it).

`/etc` is a tmpfs overlay over the boot medium's (`VFS_and_FileSystems.md`),
so these replace `Userland/RootFS/etc/{hosts,resolv.conf}` -- the defaults
for QEMU user networking -- without the medium being writable. The serial
log line is `[DHCP] lease a.b.c.d mask ... gw ... dns ... server ...`.

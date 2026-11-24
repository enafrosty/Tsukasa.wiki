# Networking Stack

Tsukasa combines native PCI network drivers, a unified NIC abstraction layer, and a port of **lwIP 2.x** to provide IPv4 DHCP, DNS, ICMP, TCP, and UDP connectivity.

---

## 1. Network Architecture

```text
+-------------------------------------------------------------------------+
|                  Userspace Applications & Network Tools                 |
|             [ping]   [net]   [fetch]   [telnet]   [net calls]           |
+-------------------------------------------------------------------------+
                                    |
                                    v (sys_netcall syscall 330 / SYS_SYSTEM)
+-------------------------------------------------------------------------+
|                        lwIP 2.x Protocol Core                           |
|    DHCP Client  |  DNS Resolver  |  ICMP (Ping)  |  TCP  |  UDP  | IPv4 |
+-------------------------------------------------------------------------+
                                    |
                                    v (nic_netif.c bridge)
+-------------------------------------------------------------------------+
|                       Unified NIC Abstraction Layer                     |
|             [TX / RX Ring Buffers] [MAC / Link State] [Stats]           |
+-------------------------------------------------------------------------+
                  |                                   |
                  v                                   v
+-----------------------------------+ +-----------------------------------+
|     Intel 8254x Gigabit (E1000)   | |         VirtIO Net Driver         |
|   - PCI 0x8086:0x100E / 0x100F    | |   - PCI 0x1AF4:0x1000             |
|   - MMIO TX/RX Rings & EEPROM MAC | |   - Split VirtQueue DMA           |
+-----------------------------------+ +-----------------------------------+
```

---

## 2. Unified NIC Abstraction (`net/nic/nic.h`)

`nic_device_t` exposes hardware-agnostic callbacks:
* `tx(data, len)`, `rx_poll(buf, max_len)`, `get_mac(mac_out)`, `link_up()`, `irq_ack()`.
* Tracks `tx_packets`, `tx_bytes`, `rx_packets`, `rx_bytes`, `rx_dropped`, and `irq_count`.

### Hardware Drivers
* **Intel E1000 (`net/nic/e1000.c`):** Supports 82540EM (`0x100E`) and 82545EM (`0x100F`) via BAR0 MMIO descriptor rings (`RDBAL`/`TDBAL`) and EEPROM/RAL0 MAC readout.
* **VirtIO-Net (`net/nic/virtio_net.c`):** Supports QEMU/KVM paravirtualized VirtIO network interfaces (`0x1AF4:0x1000`) using split VirtQueues (RX queue 0, TX queue 1).

---

## 3. Protocol Stack, Startup & Syscall Surface

* **Background Network Bootstrap:** `kernel_main_x64()` spawns a lightweight `net-bootstrap` task parented to PID 1 (`/bin/init`) that brings up lwIP and acquires a DHCP lease in QEMU user-mode networking (`-netdev user,id=u1 -device e1000,netdev=u1`), exiting cleanly and getting reaped by PID 1.
* **Current Syscall Split:**
  * `sys_socket` / `sys_bind` / `sys_connect` (syscalls `41..50`) currently serve **Unix domain sockets (`AF_UNIX`)** used by Project Vanilla and IPC services.
  * IPv4 lwIP operations (DHCP, DNS lookup, ping, TCP connect/send/recv/close, UDP send, stats) are exposed to userspace via `sys_netcall` (syscall `330`) and `SYS_SYSTEM` sub-commands (`SYSTEM_CMD_NET_*`).
* **Userland Utilities:** `ping <host>`, `net [info|dhcp]`, `fetch <url>` (HTTP GET), and `telnet <host> <port>`.

---

## 4. Planned Networking & Security Roadmap

See the [Development Roadmap](Roadmap) for upcoming networking milestones:
* Full VFS BSD socket layer supporting `AF_INET`, `AF_INET6`, `AF_UNIX` (with `SCM_RIGHTS` FD passing & `SO_PEERCRED`), `AF_PACKET`, `/dev/net/tun`, and loopback, retiring `sys_netcall`.
* IRQ-driven NIC RX/TX paths across E1000, VirtIO-net, and Realtek NICs.
* BearSSL/mbedTLS integration with a root CA store enabling HTTPS `curl`, `dhclient`, `dig`, `ping`/`ping6`, `ifconfig`, `route`, `sntp`, `httpd`, and SSH.

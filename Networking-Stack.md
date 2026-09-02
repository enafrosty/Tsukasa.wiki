# Networking Stack

Tsukasa incorporates a fully functional network stack combining native PCI hardware drivers, a unified Network Interface Card (NIC) abstraction layer, and a port of the industry-standard **lwIP (Lightweight IP)** protocol suite.

---

## 🌐 1. Network Stack Architecture

```
+-------------------------------------------------------------------------+
|                  Userspace Applications & Network Tools                 |
|            [Network GUI]  [ping]  [net]  [telnet]  [TCP Sockets]        |
+-------------------------------------------------------------------------+
                                    |
                                    v (SYS_SYSTEM Network Sub-Commands)
+-------------------------------------------------------------------------+
|                        lwIP Protocol Stack Core                         |
|   DHCP Client  |  DNS Resolver  |  ICMP (Ping)  |  TCP  |  UDP  |  IP   |
+-------------------------------------------------------------------------+
                                    |
                                    v (netif Driver Bridge: nic_netif.c)
+-------------------------------------------------------------------------+
|                       Unified NIC Abstraction Layer                     |
|            [TX / RX Ring Buffers] [Packet Filtering] [Stats]            |
+-------------------------------------------------------------------------+
                                    |
                  +-----------------+-----------------+
                  |                                   |
                  v                                   v
+-----------------------------------+ +-----------------------------------+
|     Intel 8254x Gigabit (E1000)   | |         VirtIO Net Driver         |
|   - MMIO Descriptor Rings (TX/RX) | |   - Split VirtQueue Descriptors   |
|   - EEPROM MAC & Link State       | |   - Paravirtualized DMA Transfer  |
+-----------------------------------+ +-----------------------------------+
```

---

## 🔌 2. Unified NIC Abstraction (`net/nic/nic.h`)

The kernel abstracts network hardware behind the `nic_device_t` structure:

```c
typedef struct nic_device_ops {
    int  (*tx)(const void *data, size_t len);       // Transmit packet buffer
    int  (*rx_poll)(void *buffer, size_t max_len);  // Poll received packet
    int  (*get_mac)(uint8_t mac_out[6]);            // Read hardware MAC address
    int  (*link_up)(void);                          // Check link carrier status
    void (*irq_ack)(void);                          // Acknowledge hardware interrupt
} nic_device_ops_t;

typedef struct nic_device {
    const char *driver_name;
    const char *model_name;
    uint8_t irq_line;
    uint16_t mtu;                                  // Maximum Transmission Unit (1500)
    nic_device_ops_t ops;
    void *priv;
} nic_device_t;
```

### Packet Statistics (`nic_stats_t`)
The NIC manager tracks real-time traffic metrics:
- Transmitted packets / bytes (`tx_packets`, `tx_bytes`)
- Received packets / bytes (`rx_packets`, `rx_bytes`)
- Dropped frames (`rx_dropped`)
- Hardware interrupt triggers (`irq_count`)

---

## 🏎️ 3. Hardware Device Drivers

### 1. Intel 82540EM / 82545EM Gigabit Ethernet (`e1000.c`)
- **PCI Probe:** Matches Vendor ID `0x8086`, Device IDs `0x100E` (82540EM) and `0x100F` (82545EM).
- **MMIO Configuration:** Maps BAR0 memory registers to configure Receive Control (`RCTL`), Transmit Control (`TCTL`), and Interrupt Mask Set (`IMS`).
- **Circular Descriptor Rings:**
  - **Receive Ring (RDBAL/RDBAH):** Circular buffer of 16-byte descriptors pointing to physical DMA buffers.
  - **Transmit Ring (TDBAL/TDBAH):** Manages packet transmission with hardware End-of-Packet (`EOP`) and Report Status (`RS`) flags.
- **EEPROM Access:** Reads the factory hardware MAC address directly from the EEPROM / Receive Address Low (`RAL0`) and High (`RAH0`) registers.

### 2. VirtIO Network Driver (`virtio_net.c`)
- **PCI Probe:** Matches Vendor ID `0x1AF4`, Device ID `0x1000`.
- **VirtQueue Architecture:** Implements paravirtualized split VirtQueues (Receive Queue 0, Transmit Queue 1).
- **Zero-Copy Performance:** Provides ultra-low latency packet passing under QEMU and KVM hypervisors.

---

## 📡 4. lwIP Protocol Integration (`net/lwip_arch/`)

Tsukasa incorporates the **lwIP 2.x** stack to provide full-featured, standards-compliant networking:

### Core Network Services
1. **DHCP Client:** Automatically broadcasts DHCP Discover, receives Offer/Ack, and configures:
   - Dynamic IPv4 address
   - Subnet mask (e.g. `255.255.255.0`)
   - Default Gateway router IP
   - DNS Name Server IP
2. **DNS Resolver:** Translates hostnames (e.g. `heyfrosty.space`) into IPv4 addresses via UDP port 53.
3. **ICMP Echo (Ping):** Calculates round-trip time (RTT) in milliseconds for network diagnostics.
4. **TCP / UDP Socket Layer:** Provides reliable connection-oriented streams and datagram communication.

---

## 💻 5. Network Management & Utilities

Tsukasa includes both GUI and CLI networking tools:

- **Network Manager GUI (`/apps/network`):** Displays link status, active IP address, MAC address, gateway, DNS server, and contains an interactive ping diagnostic panel.
- **`net info`:** Prints interface hardware configuration and IP parameters to the console.
- **`net dhcp`:** Force-renews the DHCP lease.
- **`ping <host>`:** Tests remote host connectivity with round-trip latency reporting.
- **`telnet <host> <port>`:** Opens an interactive TCP terminal session with remote servers.

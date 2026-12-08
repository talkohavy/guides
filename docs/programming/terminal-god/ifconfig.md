# `ifconfig`: A Quick Guide

## 1. What is `ifconfig`?

`ifconfig` (interface configuration) displays and configures network interfaces.

Use it when you want to:

- See your machine's IP address.
- List the network interfaces on your machine (`eth0`, `en0`, `lo`, etc.).
- Check whether an interface is up or down.
- Find an interface's MAC address.
- Temporarily assign an IP address, change the MTU, or bring an interface up/down.

**Important:** On modern Linux, `ifconfig` is **deprecated** in favor of `ip` (from the `iproute2` package). Many minimal distros and Docker images don't ship it at all. On **macOS** (and BSD), `ifconfig` is still the standard tool, and `ip` doesn't exist.

If it's missing on Linux:

```bash
sudo apt install net-tools   # Debian / Ubuntu
sudo dnf install net-tools   # Fedora / RHEL
```

---

## 2. The Most Important Commands

### Show active interfaces

```bash
ifconfig
```

On Linux, this shows only interfaces that are **up**. On macOS, it shows all interfaces.

### Show all interfaces (including down ones)

```bash
ifconfig -a
```

### Show a specific interface

```bash
ifconfig eth0     # Linux
ifconfig en0      # macOS (usually Wi-Fi / primary)
```

---

## 3. Understanding the Output

```bash
ifconfig eth0
```

```
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.42  netmask 255.255.255.0  broadcast 192.168.1.255
        inet6 fe80::a00:27ff:fe4e:66a1  prefixlen 64  scopeid 0x20<link>
        ether 08:00:27:4e:66:a1  txqueuelen 1000  (Ethernet)
        RX packets 12345  bytes 9876543 (9.4 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 6789  bytes 1234567 (1.1 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

| Field       | Meaning                                                          |
| ----------- | ---------------------------------------------------------------- |
| `flags`     | Interface state. `UP` = enabled, `RUNNING` = link is active      |
| `mtu`       | Maximum Transmission Unit: the largest packet size, in bytes     |
| `inet`      | IPv4 address                                                     |
| `netmask`   | Subnet mask (`255.255.255.0` is the same as `/24`)               |
| `broadcast` | Broadcast address of the subnet                                  |
| `inet6`     | IPv6 address (`fe80::` addresses are link-local)                 |
| `ether`     | MAC address                                                      |
| `RX` / `TX` | Received / transmitted packet and byte counters, plus error info |

---

## 4. Common Interface Names

| Name              | What it usually is                                         |
| ----------------- | ---------------------------------------------------------- |
| `lo` / `lo0`      | Loopback (`127.0.0.1`). `lo` on Linux, `lo0` on macOS      |
| `eth0`            | First Ethernet interface (classic Linux naming)            |
| `ens33`, `enp0s3` | Ethernet with "predictable" naming (modern Linux)          |
| `wlan0`, `wlp2s0` | Wi-Fi on Linux                                             |
| `en0`, `en1`      | Primary network interfaces on macOS (`en0` is often Wi-Fi) |
| `docker0`         | Docker's default bridge network                            |
| `veth*`           | Virtual Ethernet pairs (one end in a container)            |
| `utun*`, `tun0`   | VPN tunnels                                                |

---

## 5. Getting Just the IP Address

### Linux

```bash
ifconfig eth0 | grep 'inet '
ifconfig eth0 | awk '/inet / {print $2}'
```

### macOS

```bash
ifconfig en0 | awk '/inet / {print $2}'
ipconfig getifaddr en0   # macOS-only shortcut that prints just the IP
```

---

## 6. Configuring Interfaces

All of these need `sudo`, and **none of them persist after a reboot**. For permanent configuration, use your OS's network manager (Netplan, NetworkManager, `/etc/network/interfaces`, or macOS System Settings).

### Bring an interface up or down

```bash
sudo ifconfig eth0 up
sudo ifconfig eth0 down
```

### Assign an IP address

```bash
sudo ifconfig eth0 192.168.1.50 netmask 255.255.255.0
```

### Add a second IP address (alias)

```bash
sudo ifconfig eth0:1 192.168.1.51 netmask 255.255.255.0          # Linux
sudo ifconfig en0 alias 192.168.1.51 netmask 255.255.255.0       # macOS
```

### Change the MTU

```bash
sudo ifconfig eth0 mtu 9000
```

### Change the MAC address

```bash
sudo ifconfig eth0 hw ether 00:11:22:33:44:55   # Linux
sudo ifconfig en0 ether 00:11:22:33:44:55       # macOS
```

### Enable promiscuous mode

Makes the interface accept all packets it sees, not just ones addressed to it. Useful for packet sniffing.

```bash
sudo ifconfig eth0 promisc
sudo ifconfig eth0 -promisc   # disable
```

---

## 7. Understanding the Flags

| Option | Meaning                                             | Example       |
| ------ | --------------------------------------------------- | ------------- |
| `-a`   | Show all interfaces, including those that are down  | `ifconfig -a` |
| `-s`   | Short summary table, like `netstat -i` (Linux only) | `ifconfig -s` |
| `-l`   | List interface names only (macOS only)              | `ifconfig -l` |
| `-u`   | Show only interfaces that are up (macOS only)       | `ifconfig -u` |

---

## 8. Quick Reference

| Goal                 | `ifconfig`                                              | `ip` equivalent                                   |
| -------------------- | ------------------------------------------------------- | ------------------------------------------------- |
| Show all interfaces  | `ifconfig -a`                                           | `ip addr show`                                    |
| Show one interface   | `ifconfig eth0`                                         | `ip addr show eth0`                               |
| Bring interface up   | `sudo ifconfig eth0 up`                                 | `sudo ip link set eth0 up`                        |
| Bring interface down | `sudo ifconfig eth0 down`                               | `sudo ip link set eth0 down`                      |
| Assign an IP         | `sudo ifconfig eth0 192.168.1.50 netmask 255.255.255.0` | `sudo ip addr add 192.168.1.50/24 dev eth0`       |
| Change MTU           | `sudo ifconfig eth0 mtu 9000`                           | `sudo ip link set eth0 mtu 9000`                  |
| Change MAC           | `sudo ifconfig eth0 hw ether 00:11:22:33:44:55`         | `sudo ip link set eth0 address 00:11:22:33:44:55` |

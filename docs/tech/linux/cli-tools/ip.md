# `ip`: A Quick Guide

## 1. What is `ip`?

`ip` - a modern Linux tool for **viewing and configuring networking**.

Comes from the `iproute2` package, and replaces older tools like `ifconfig`, `route`, and `arp`.

Use it when you want to:

- See an interface's IP address (`ip addr show eth0`).
- Check whether an interface is up and has a link.
- Inspect the routing table and default gateway.
- Find out which interface is used to reach a given host.
- Temporarily add/remove IPs, change MTU, or bring interfaces up/down.

**Important:** `ip` is **Linux-only**. On macOS, use `ifconfig` instead, or install a compatible wrapper with `brew install iproute2mac`.

---

## 2. The Structure of an `ip` Command

```bash
ip [OPTIONS] OBJECT COMMAND [ARGS]
```

The **object** is what you're working with:

| Object  | Short | What it manages                               |
| ------- | ----- | --------------------------------------------- |
| `addr`  | `a`   | IP addresses on interfaces                    |
| `link`  | `l`   | The interfaces themselves (up/down, MTU, MAC) |
| `route` | `r`   | The routing table                             |
| `neigh` | `n`   | The neighbor (ARP) table                      |

The **command** is usually `show` (the default), `add`, `del`, or `set`.

Everything can be abbreviated, so these are all the same:

```bash
ip address show eth0
ip addr show eth0
ip a show eth0
ip a s eth0
```

---

## 3. The Most Important Commands

### Show the IP addresses of one interface

```bash
ip addr show eth0
```

### Show all interfaces and their addresses

```bash
ip addr
ip a
```

### Show IPv4 only (or IPv6 only)

```bash
ip -4 addr show eth0
ip -6 addr show eth0
```

### Show the routing table

```bash
ip route
ip r
```

---

## 4. Understanding the Output of `ip addr show eth0`

```
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:4e:66:a1 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.42/24 brd 192.168.1.255 scope global dynamic eth0
       valid_lft 85934sec preferred_lft 85934sec
    inet6 fe80::a00:27ff:fe4e:66a1/64 scope link
       valid_lft forever preferred_lft forever
```

| Part                   | Meaning                                                                                                         |
| ---------------------- | --------------------------------------------------------------------------------------------------------------- |
| `2:`                   | Interface index                                                                                                 |
| `<...UP,LOWER_UP>`     | `UP` = interface is enabled. `LOWER_UP` = physical link detected (cable plugged in)                             |
| `NO-CARRIER`           | (if present) Interface is enabled but there's no link                                                           |
| `mtu 1500`             | Maximum packet size in bytes                                                                                    |
| `state UP`             | Operational state: `UP`, `DOWN`, or `UNKNOWN` (normal for `lo`)                                                 |
| `link/ether`           | MAC address                                                                                                     |
| `inet 192.168.1.42/24` | IPv4 address with its subnet prefix (`/24` = `255.255.255.0`)                                                   |
| `brd`                  | Broadcast address                                                                                               |
| `scope global`         | Address is reachable from outside the host. `scope link` = local network only. `scope host` = this machine only |
| `dynamic`              | Address was assigned by DHCP                                                                                    |
| `valid_lft`            | How long the DHCP lease remains valid                                                                           |
| `inet6`                | IPv6 address (`fe80::` addresses are link-local)                                                                |

---

## 5. Understanding the Flags

| Option           | Meaning                                               | Example                |
| ---------------- | ----------------------------------------------------- | ---------------------- |
| `-4`             | IPv4 only                                             | `ip -4 a`              |
| `-6`             | IPv6 only                                             | `ip -6 a`              |
| `-br`, `-brief`  | One line per interface, compact                       | `ip -br a`             |
| `-c`, `-color`   | Colorized output                                      | `ip -c a`              |
| `-s`, `-stats`   | Include statistics (packets, bytes, errors)           | `ip -s link show eth0` |
| `-o`, `-oneline` | Each record on a single line (great for `grep`/`awk`) | `ip -o -4 a`           |
| `-j`, `-json`    | JSON output (great for `jq`)                          | `ip -j a`              |
| `-p`, `-pretty`  | Pretty-print JSON (use with `-j`)                     | `ip -j -p a`           |

Flags can be combined:

```bash
ip -c -br -4 a
```

---

## 6. Getting Just the IP Address

```bash
# With the /prefix, e.g. 192.168.1.42/24
ip -4 -br addr show eth0 | awk '{print $3}'

# Without the /prefix, e.g. 192.168.1.42
ip -4 -o addr show eth0 | awk '{print $4}' | cut -d/ -f1

# With jq
ip -j -4 addr show eth0 | jq -r '.[0].addr_info[0].local'
```

---

## 7. Interfaces (`ip link`)

### List interfaces (no IP info)

```bash
ip link
ip -br link
```

### Show traffic statistics for an interface

```bash
ip -s link show eth0
```

Useful for spotting `errors` and `dropped` packets.

### Bring an interface up or down

```bash
sudo ip link set eth0 up
sudo ip link set eth0 down
```

### Change the MTU

```bash
sudo ip link set eth0 mtu 9000
```

### Change the MAC address

```bash
sudo ip link set eth0 down
sudo ip link set eth0 address 00:11:22:33:44:55
sudo ip link set eth0 up
```

---

## 8. Addresses (`ip addr`)

### Add an IP address

```bash
sudo ip addr add 192.168.1.50/24 dev eth0
```

Unlike `ifconfig`, this **adds** the address. An interface can have multiple IPs, and no alias interfaces like `eth0:1` are needed.

### Remove an IP address

```bash
sudo ip addr del 192.168.1.50/24 dev eth0
```

### Remove all IPs from an interface

```bash
sudo ip addr flush dev eth0
```

---

## 9. Routes (`ip route`)

### Show the routing table

```bash
ip route
```

```
default via 192.168.1.1 dev eth0 proto dhcp metric 100
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.42 metric 100
```

The `default via ...` line is your **default gateway**.

### Which route and interface would be used to reach a host?

```bash
ip route get 8.8.8.8
```

```
8.8.8.8 via 192.168.1.1 dev eth0 src 192.168.1.42 uid 1000
```

Very handy for debugging VPNs, Docker networks, and multi-NIC machines.

### Add or remove routes

```bash
sudo ip route add default via 192.168.1.1
sudo ip route add 10.0.0.0/8 via 192.168.1.1 dev eth0
sudo ip route del 10.0.0.0/8
```

---

## 10. Neighbors (`ip neigh`)

Shows the ARP table, i.e. which MAC addresses belong to which IPs on your local network:

```bash
ip neigh
```

```
192.168.1.1 dev eth0 lladdr aa:bb:cc:dd:ee:ff REACHABLE
```

---

## 11. Watching for Changes

Print network events (address added, link went down, route changed) as they happen:

```bash
ip monitor
```

---

## 12. Making Changes Permanent

Every `add`, `del`, and `set` command above takes effect immediately, but **is lost after a reboot**. For permanent changes, use your distro's network configuration:

- **Ubuntu:** Netplan (`/etc/netplan/*.yaml`)
- **Fedora / RHEL / desktops:** NetworkManager (`nmcli`)
- **Debian (classic):** `/etc/network/interfaces`

---

## 13. Quick Reference

| Goal                      | Command                                     |
| ------------------------- | ------------------------------------------- |
| Show one interface's IPs  | `ip addr show eth0`                         |
| Show all IPs (compact)    | `ip -br a`                                  |
| IPv4 only                 | `ip -4 a`                                   |
| List interfaces           | `ip -br link`                               |
| Interface stats           | `ip -s link show eth0`                      |
| Bring interface up / down | `sudo ip link set eth0 up` / `down`         |
| Add an IP                 | `sudo ip addr add 192.168.1.50/24 dev eth0` |
| Remove an IP              | `sudo ip addr del 192.168.1.50/24 dev eth0` |
| Show routes               | `ip route`                                  |
| Which route to a host     | `ip route get 8.8.8.8`                      |
| Add default gateway       | `sudo ip route add default via 192.168.1.1` |
| ARP table                 | `ip neigh`                                  |

# Chapter 16: Linux Networking Stack

---

## 16.1 Network Layers in Linux

```
Application (HTTP, SSH, DNS)    ← User space
Socket API (Berkeley sockets)   ← System call interface
Transport (TCP, UDP, SCTP)      ← Kernel space
Network (IPv4, IPv6, ICMP)
Data Link (Ethernet, Wi-Fi)
Physical (NIC hardware)         ← Hardware
```

## 16.2 Network Configuration (iproute2)

```bash
# Show interfaces and addresses
ip addr show
ip -4 addr show              # IPv4 only
ip link show                  # Link layer info

# Configure interface
ip addr add 192.168.1.10/24 dev eth0
ip link set eth0 up
ip link set eth0 down

# Routing
ip route show                 # Show routing table
ip route add default via 192.168.1.1
ip route add 10.0.0.0/8 via 192.168.1.1 dev eth0

# DNS
cat /etc/resolv.conf
resolvectl status             # systemd-resolved

# Diagnostics
ping -c 4 8.8.8.8
traceroute google.com
ss -tulnp                     # Socket statistics (sockets listening)
ss -s                         # Socket summary
curl -v https://example.com   # HTTP debugging
dig google.com                # DNS lookup
```

## 16.3 Firewall (nftables/iptables)

```bash
# iptables (legacy but widely used)
iptables -L -n -v                          # List rules
iptables -A INPUT -p tcp --dport 22 -j ACCEPT   # Allow SSH
iptables -A INPUT -p tcp --dport 80 -j ACCEPT   # Allow HTTP
iptables -P INPUT DROP                     # Default: drop all input

# nftables (modern replacement)
nft list ruleset
nft add table inet filter
nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
nft add rule inet filter input tcp dport 22 accept
```

## 16.4 Network Namespaces

```bash
# Create isolated network namespace
ip netns add test_ns
ip netns exec test_ns ip link show    # Only loopback!

# Connect namespaces with virtual ethernet pair
ip link add veth0 type veth peer name veth1
ip link set veth1 netns test_ns
ip addr add 10.0.0.1/24 dev veth0
ip netns exec test_ns ip addr add 10.0.0.2/24 dev veth1
ip link set veth0 up
ip netns exec test_ns ip link set veth1 up

ping 10.0.0.2   # Works across namespaces!
```

## 16.5 Socket Programming Quick Reference

```c
// TCP server essentials
int server_fd = socket(AF_INET, SOCK_STREAM, 0);
int opt = 1;
setsockopt(server_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

struct sockaddr_in addr = {
    .sin_family = AF_INET,
    .sin_addr.s_addr = INADDR_ANY,
    .sin_port = htons(8080)
};
bind(server_fd, (struct sockaddr *)&addr, sizeof(addr));
listen(server_fd, SOMAXCONN);

while (1) {
    int client = accept(server_fd, NULL, NULL);
    // Handle client...
    close(client);
}
```

## 16.6 Network Monitoring

```bash
tcpdump -i eth0 port 80                  # Capture HTTP traffic
tcpdump -i any -w capture.pcap           # Save to file
nethogs                                   # Per-process bandwidth
iftop                                     # Per-connection bandwidth
nload                                     # Interface bandwidth graph
```

---

**Next**: [Chapter 17: Systemd and Init →](./17_Systemd_And_Init.md)

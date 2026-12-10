<div align="center">

# Hybrid VMware ESXi ↔ Oracle Cloud Network

### Network Functions Virtualization (NFV): connecting an on-premises VMware site to Oracle Cloud Infrastructure through a site-to-site WireGuard VPN

![VMware ESXi](https://img.shields.io/badge/VMware-ESXi-607078?style=for-the-badge&logo=vmware&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-Firewall-D94F00?style=for-the-badge&logo=opnsense&logoColor=white)
![VyOS](https://img.shields.io/badge/VyOS-Router-1A1A1A?style=for-the-badge)
![WireGuard](https://img.shields.io/badge/WireGuard-VPN-88171A?style=for-the-badge&logo=wireguard&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle-Cloud-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![HAProxy](https://img.shields.io/badge/HAProxy-Load%20Balancer-106DA9?style=for-the-badge)
![Nginx](https://img.shields.io/badge/Nginx-Web-009639?style=for-the-badge&logo=nginx&logoColor=white)

[Demo](#-demo-video) •
[Architecture](#-architecture) •
[Traffic Flow](#-how-traffic-flows) •
[Configuration](#configuration-reference) •
[Verification](#-verification--testing) •
[Troubleshooting](#-troubleshooting)

</div>

---

## Overview

This project builds a **hybrid infrastructure** in which every network function (firewall, router, DNS/DHCP, VPN gateway, load balancer) runs as a **virtual machine** instead of a dedicated appliance. That is the core idea of **NFV (Network Functions Virtualization)**.

Two sites are connected:

| Site | Platform | Role |
|------|----------|------|
| **Local site** | VMware ESXi | Hosts the client network, the OPNsense firewall, the VyOS router and the dnsmasq DNS/DHCP server |
| **Cloud site** | Oracle Cloud Infrastructure (OCI) | Hosts the VPN gateway / HAProxy load balancer and two Nginx web servers |

The sites are joined by an encrypted **WireGuard site-to-site tunnel** (`wg0`, UDP `51820`). A machine on the local LAN reaches the cloud's private addresses as if they were on the same network, and HAProxy shares its requests between the two web servers.

### Key features

- **Encrypted site-to-site VPN** with WireGuard between OPNsense and an OCI VM
- **Perimeter security** with OPNsense: WAN, LAN and WireGuard rules, NAT and port forwarding
- **Internal routing** through a VyOS virtual router for the `192.168.20.0/24` segment
- **DNS and DHCP** for the local network from a lightweight dnsmasq VM
- **Load balancing** with HAProxy (round-robin) across two Nginx backends
- **Two ways in**: from the internet via the public IP, and privately from the local site through the tunnel

---

## Demo Video

<div align="center">

[![Watch the demo](Demo/demo-thumbnail.jpg)](Demo/demo.mp4)

**Click the image to watch the full demo (1 min 35 s)**: [`Demo/demo.mp4`](Demo/demo.mp4)

</div>

The video uses a split screen: the **local site** (ESXi, Debian VM, OPNsense) on the left and the **Oracle Cloud** side (loadmachine) on the right. It shows:

| # | Step | What it proves |
|---|------|----------------|
| 1 | `ping 10.0.0.67` from the Debian VM (`192.168.10.5`) | The local LAN reaches the cloud's **private** IP through the tunnel (0% loss, ~16 ms) |
| 2 | Repeated `curl http://10.0.0.67` | HAProxy answers `Server One`, `Server Two`, `Server One`… so **round-robin load balancing** works over the VPN |
| 3 | Browser on `http://84.8.216.169` | The same service is reachable from the **public internet** |
| 4 | `sudo tcpdump -i wg0 icmp` on the loadmachine | ICMP packets from `192.168.10.5` arrive **inside `wg0`**, so the traffic really goes through the tunnel |
| 5 | OPNsense → *VPN ▸ WireGuard ▸ Status* | Interface `wg_cloud` and peer `Loadmachine` (`84.8.216.169:51820`) are up, with a recent handshake and traffic counters |

---

## Architecture

<div align="center">

![Hybrid architecture: on-premises ESXi to Oracle Cloud](architecture/Architecture-Local-Cloud.jpeg)

</div>

### Components

#### Local site (VMware ESXi)

| Component | Address | Role |
|-----------|---------|------|
| **VMware ESXi host** | Local LAN `192.168.1.0/24` | Type-1 hypervisor that runs every local network function as a VM |
| **OPNsense firewall** | LAN `192.168.10.1/24` · WAN `192.168.1.122` · WG `10.9.0.2` | Default gateway and security boundary of the local site. It terminates the WireGuard tunnel, applies the firewall rules, does outbound NAT and forwards WAN `2222` → `192.168.10.5:22` for SSH |
| **VyOS router** | `192.168.10.2` (gateway `VYOS_GW`) | Routes the internal `192.168.20.0/24` segment. OPNsense has a static route to it through VyOS |
| **dnsmasq / Debian VM** | `192.168.10.5/24`, gateway `192.168.10.1` | DNS and DHCP for the LAN. Also used as the test client in the demo |

#### Connectivity plane

| Parameter | Value |
|-----------|-------|
| Protocol | WireGuard (UDP `51820`) |
| Tunnel network | `10.9.0.0/24` |
| Local endpoint (OPNsense) | `10.9.0.2` |
| Cloud endpoint (loadmachine) | `10.9.0.1`, public `84.8.216.169:51820` |
| Networks routed through the tunnel | `192.168.10.0/24` ⇄ `10.9.0.0/24` ⇄ `10.0.0.0/24` |

#### Oracle Cloud Infrastructure

| Component | Address | Role |
|-----------|---------|------|
| **loadmachine** | Private `10.0.0.67` · public `84.8.216.169` · WG `10.9.0.1` | WireGuard peer and VPN gateway, with IP forwarding and masquerade on. It also runs **HAProxy**, which receives HTTP traffic from the tunnel and from the internet |
| **Nginx: Server One** | `10.0.0.117` | Web backend #1 (answers `<h1>Server One</h1>`) |
| **Nginx: Server Two** | `10.0.0.82` | Web backend #2 (answers `<h1>Server Two</h1>`) |

> [!NOTE]
> The addresses above match the running deployment shown in the demo video. In the architecture image, the HAProxy and Nginx labels (`.117`, `.82`, `.67`) are in a different order. When the two disagree, follow the demo.

### Addressing plan

| Network | CIDR | Where |
|---------|------|-------|
| Home / ISP LAN (OPNsense WAN) | `192.168.1.0/24` | Local site |
| Local LAN | `192.168.10.0/24` | Behind OPNsense |
| Internal segment | `192.168.20.0/24` | Behind VyOS |
| WireGuard transit | `10.9.0.0/24` | Tunnel |
| OCI VCN subnet | `10.0.0.0/24` | Oracle Cloud |

---

## How Traffic Flows

### Local client → cloud web service (through the VPN)

```mermaid
sequenceDiagram
    autonumber
    participant C as Debian 192.168.10.5
    participant O as OPNsense (wg0 10.9.0.2)
    participant L as loadmachine (wg0 10.9.0.1 / 10.0.0.67)
    participant S1 as Server One 10.0.0.117
    participant S2 as Server Two 10.0.0.82

    C->>O: HTTP GET 10.0.0.67 (default gateway 192.168.10.1)
    Note over O: Route 10.0.0.0/24 → wg0<br/>Firewall rule on the WireGuard interface
    O->>L: Encrypted WireGuard packet (UDP 51820 to 84.8.216.169)
    Note over L: Decrypts on wg0<br/>HAProxy frontend :80
    L->>S1: Request #1 (round-robin)
    S1-->>L: <h1>Server One</h1>
    L-->>O: Reply through wg0
    O-->>C: Server One
    C->>O: HTTP GET 10.0.0.67 (again)
    O->>L: Through the tunnel
    L->>S2: Request #2 (round-robin)
    S2-->>L: <h1>Server Two</h1>
    L-->>C: Server Two (through the tunnel)
```

### Internet user → cloud web service

```
Browser ──HTTP── 84.8.216.169:80 (loadmachine / HAProxy) ──round-robin── 10.0.0.117 | 10.0.0.82
```

### Why masquerading is needed on the loadmachine

The Nginx servers only know the VCN routes, so they have no route back to `192.168.10.0/24` or `10.9.0.0/24`. The loadmachine **masquerades (SNATs)** traffic from those networks to its own address `10.0.0.67`. Replies therefore come back to the loadmachine, which returns them through the tunnel. Without masquerading, the replies would go to the OCI default gateway and be dropped.

---

## Configuration Reference

> [!IMPORTANT]
> The snippets below show the configuration used in this lab. Keys are placeholders. **Never commit real private keys.**

### 1. OCI: loadmachine (WireGuard gateway)

**`/etc/wireguard/wg0.conf`**

```ini
[Interface]
Address    = 10.9.0.1/24
ListenPort = 51820
PrivateKey = <LOADMACHINE_PRIVATE_KEY>

# Forward and masquerade traffic coming from the tunnel and the local site
PostUp   = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -A FORWARD -o wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -s 10.9.0.0/24 -o enp0s5 -j MASQUERADE; iptables -t nat -A POSTROUTING -s 192.168.0.0/16 -o enp0s5 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -D FORWARD -o wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -s 10.9.0.0/24 -o enp0s5 -j MASQUERADE; iptables -t nat -D POSTROUTING -s 192.168.0.0/16 -o enp0s5 -j MASQUERADE

[Peer]
# OPNsense (local site)
PublicKey  = <OPNSENSE_PUBLIC_KEY>
AllowedIPs = 10.9.0.2/32, 192.168.10.0/24, 192.168.20.0/24
```

**Turn on IP forwarding and start the tunnel**

```bash
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-wireguard.conf
sudo sysctl --system

sudo systemctl enable --now wg-quick@wg0
sudo wg show
```

**OCI networking checklist**

| Item | Setting |
|------|---------|
| Security List / NSG: ingress | `UDP 51820` from `0.0.0.0/0` (or from the local site's public IP) |
| Security List / NSG: ingress | `TCP 80` from `0.0.0.0/0` (public web access) |
| Security List / NSG: ingress | `TCP 80` and `ICMP` from `10.0.0.0/24` (HAProxy → backends) |
| loadmachine VNIC | **Skip source/destination check** turned on (needed because it routes traffic that is not addressed to it) |
| Host firewall (Ubuntu images) | Allow `51820/udp` and `80/tcp` in the iptables rules OCI ships with the image |

### 2. OCI: HAProxy on the loadmachine

**`/etc/haproxy/haproxy.cfg`** (relevant part)

```haproxy
frontend http_front
    bind *:80
    mode http
    default_backend web_servers

backend web_servers
    mode http
    balance roundrobin
    option httpchk GET /
    server server_one 10.0.0.117:80 check
    server server_two 10.0.0.82:80  check
```

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg   # validate
sudo systemctl restart haproxy
```

### 3. OCI: Nginx backends

Each backend serves a page that names it, so you can see the load balancing at work:

```bash
# On 10.0.0.117
echo "<h1>Server One</h1>" | sudo tee /var/www/html/index.html
# On 10.0.0.82
echo "<h1>Server Two</h1>" | sudo tee /var/www/html/index.html

sudo systemctl enable --now nginx
```

### 4. Local site: OPNsense

| Menu | Setting |
|------|---------|
| **VPN ▸ WireGuard ▸ Instances** | Instance `wg_cloud`: tunnel address `10.9.0.2/24`, listen port `51820`, key pair generated |
| **VPN ▸ WireGuard ▸ Peers** | Peer `Loadmachine`: endpoint `84.8.216.169:51820`, allowed IPs `10.9.0.0/24, 10.0.0.0/24`, keepalive `25` |
| **Interfaces ▸ Assignments** | Assign `wg0` as an interface (for example `WG_CLOUD`) and enable it |
| **System ▸ Gateways** | `WAN_DHCP` → `192.168.1.1` · `VYOS_GW` → `192.168.10.2` |
| **System ▸ Routes** | `192.168.20.0/24` via `VYOS_GW`. `10.0.0.0/24` is reached through the WireGuard peer's allowed IPs |
| **Firewall ▸ Rules ▸ WAN** | Allow `UDP 51820` · allow the `2222` port-forward rule |
| **Firewall ▸ Rules ▸ LAN** | Allow `192.168.10.0/24` → `10.0.0.0/24` |
| **Firewall ▸ Rules ▸ WireGuard** | Allow return and cloud → LAN traffic that you need |
| **Firewall ▸ NAT ▸ Port Forward** | WAN `TCP 2222` → `192.168.10.5:22` (SSH to the dnsmasq VM) |
| **Firewall ▸ NAT ▸ Outbound** | Hybrid mode, with a rule for LAN traffic leaving through the WAN and the tunnel |

### 5. Local site: VyOS

```bash
configure
set interfaces ethernet eth0 address '192.168.10.2/24'
set interfaces ethernet eth1 address '192.168.20.1/24'
set protocols static route 0.0.0.0/0 next-hop 192.168.10.1
commit ; save
```

### 6. Local site: dnsmasq

**`/etc/dnsmasq.conf`** (example)

```ini
interface=ens192
domain=lab.local
dhcp-range=192.168.10.100,192.168.10.200,255.255.255.0,12h
dhcp-option=option:router,192.168.10.1
dhcp-option=option:dns-server,192.168.10.5
server=1.1.1.1
```

---

## Verification & Testing

Run these checks in order. Each one tests one layer of the setup.

| # | Where | Command | Expected result |
|---|-------|---------|-----------------|
| 1 | OPNsense | *VPN ▸ WireGuard ▸ Status* | Peer `Loadmachine` online, handshake under 2 min, sent and received counters going up |
| 2 | loadmachine | `sudo wg show` | `latest handshake: … seconds ago`, transfer in both directions |
| 3 | Debian `192.168.10.5` | `ping 10.9.0.1` | Replies from the far end of the tunnel |
| 4 | Debian `192.168.10.5` | `ping 10.0.0.67` | `0% packet loss`, about 15–20 ms |
| 5 | loadmachine | `sudo tcpdump -i wg0 icmp` | `192.168.10.5 > loadmachine… ICMP echo request` and the matching replies |
| 6 | Debian `192.168.10.5` | `for i in $(seq 6); do curl -s http://10.0.0.67; done` | The `Server One` and `Server Two` responses alternate |
| 7 | Any browser | `http://84.8.216.169` | The page loads, and refreshing switches between backends |
| 8 | Outside the LAN | `ssh -p 2222 user@<OPNsense-WAN>` | SSH session on the dnsmasq VM |

**Sample output from the demo**

```text
youssef@debian:~$ ping 10.0.0.67
64 bytes from 10.0.0.67: icmp_seq=1 ttl=63 time=17.3 ms
64 bytes from 10.0.0.67: icmp_seq=2 ttl=63 time=16.9 ms
--- 10.0.0.67 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss

youssef@debian:~$ curl http://10.0.0.67
<h1>Server Two</h1>
youssef@debian:~$ curl http://10.0.0.67
<h1>Server One</h1>
```

> `ttl=63` means exactly **one routed hop** (OPNsense) on the way, which is what you expect from a tunnel that is set up correctly.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| No WireGuard handshake | UDP `51820` blocked by the OCI Security List or the host iptables | Open `51820/udp` in both places. Check the endpoint IP and port and the public keys |
| Handshake OK but ping fails | `AllowedIPs` missing a network, or IP forwarding off | Add `192.168.10.0/24` to the loadmachine peer and `10.0.0.0/24` to the OPNsense peer. Check `sysctl net.ipv4.ip_forward` |
| Can ping `10.0.0.67` but not the backends | No masquerade, or the OCI *source/destination check* is on | Add the `MASQUERADE` rule and turn on *Skip source/destination check* on the VNIC |
| `curl` always returns the same server | One backend is down or fails the health check | `systemctl status nginx` on the backend. Check `option httpchk` and the HAProxy logs |
| Tunnel drops after a while | NAT on the local side expires the UDP mapping | Set `PersistentKeepalive = 25` on the OPNsense peer |
| `192.168.20.0/24` unreachable | Static route or VyOS default route missing | Check the OPNsense route via `VYOS_GW` and the VyOS `0.0.0.0/0 → 192.168.10.1` route |

---

## Security Considerations

- **Keys**: generate a separate key pair for each peer and keep private keys out of the repository.
- **Least privilege**: restrict UDP `51820` on OCI to the local site's public IP where possible.
- **Segmentation**: allow only the flows you need (LAN → `10.0.0.0/24:80`, ICMP for diagnostics) on the OPNsense WireGuard interface.
- **SSH exposure**: the WAN `2222` forward is for lab use. In production, use the VPN or a bastion host and SSH keys only.
- **HTTPS**: add TLS termination on HAProxy (for example with Let's Encrypt) before exposing the service publicly.

---

## Repository Structure

```text
.
├── architecture/
│   └── Architecture-Local-Cloud.jpeg   # Full architecture diagram
├── Demo/
│   ├── demo.mp4                        # End-to-end demonstration video
│   └── demo-thumbnail.jpg              # Thumbnail used in this README
└── README.md                           # Project documentation (this file)
```

---

## Roadmap

- [ ] Commit the sanitized configuration exports (OPNsense XML, VyOS `config.boot`, `haproxy.cfg`, `dnsmasq.conf`)
- [ ] Automate the OCI side with Terraform and the VM setup with Ansible
- [ ] HTTPS on HAProxy with automatic certificate renewal
- [ ] Monitoring (Prometheus, Grafana, HAProxy stats page)
- [ ] High availability: a second WireGuard gateway or OCI Network Load Balancer

---

<div align="center">

## Authors

<table>
  <tr>
    <td align="center" width="200">
      <a href="https://github.com/abdelhadielmoujibi">
        <img src="https://github.com/abdelhadielmoujibi.png?size=200" width="110" height="110" alt="abdelhadielmoujibi" style="border-radius:50%"/>
      </a>
      <br/>
      <b>Abdelhadi El Moujibi</b>
      <br/>
      <sub><a href="https://github.com/abdelhadielmoujibi">@abdelhadielmoujibi</a></sub>
    </td>
    <td align="center" width="200">
      <a href="https://github.com/nj-ysf">
        <img src="https://github.com/nj-ysf.png?size=200" width="110" height="110" alt="nj-ysf" style="border-radius:50%"/>
      </a>
      <br/>
      <b>Youssef</b>
      <br/>
      <sub><a href="https://github.com/nj-ysf">@nj-ysf</a></sub>
    </td>
  </tr>
</table>

<br/>

<a href="https://github.com/abdelhadielmoujibi/hybrid-vmware-oci-network/stargazers">
  <img src="https://img.shields.io/github/stars/abdelhadielmoujibi/hybrid-vmware-oci-network?style=for-the-badge&label=Star%20this%20project&color=F80000" alt="GitHub stars"/>
</a>

<sub>If this project helped you, consider giving it a star.</sub>

<br/><br/>

<img src="https://img.shields.io/badge/NFV%20Project-On--Premises%20to%20Cloud-1F2937?style=flat-square" alt="NFV project"/>

<sub><i>Network virtualization from on-premises to the cloud</i></sub>

</div>

# 1. Proposed Hybrid Infrastructure Architecture
### On-Premises Local Environment to Oracle Cloud Infrastructure (OCI) Deployment

This repository documents the deployment, configuration, and networking setup for a secure, hybrid infrastructure bridging an on-premises VMware ESXi environment with Oracle Cloud Infrastructure (OCI) via a dedicated WireGuard VPN tunnel.

---

## Architecture Overview

![Architecture Diagram](docs/architecture-diagram.png)

The infrastructure consists of two main environments connected securely across the internet:

### 1. On-Premises Local Environment (ESXi Host 1 - `192.168.1.122`)
* **`dnsmasq` VM (`192.168.10.5/24`)**: Provides internal DNS and DHCP services. Gateway set to `192.168.10.1`. SSH accessible via OPNsense port forward (WAN:2222 -> 192.168.10.5:22).
* **`VyOS` Router VM (`192.168.20.0/24`)**: Manages internal routing and transit.
* **`OPNsense` Firewall VM (`192.168.10.1/24`)**: 
  * Core gateway and security boundary.
  * WireGuard tunnel interface (`10.9.0.2/24`) connected to OCI peer (`84.8.216.169:51820`).
  * Explicit routing for `192.168.20.0/24` via VyOS.
  * Outbound NAT configured for cloud transit.
  * Firewall rules configured on WAN, LAN, and WireGuard interfaces.
  * WAN Port Forward: `2222` -> `192.168.10.5:22` (for remote SSH access to `dnsmasq`).

### 2. Connectivity Plane
* **WireGuard VPN Tunnel**:
  * On-Premises Endpoint: `10.9.0.2`
  * OCI Endpoint: `84.8.216.169:51820`
  * Transit Route: `192.168.10.0/24` <---> `10.9.0.0/24` <---> `10.0.0.0/24`

### 3. Oracle Cloud Infrastructure (OCI - VCN `10.0.0.0/16`)
* **Loadmachine / VPN Gateway (`84.8.216.169` / `enp0s5`)**:
  * WireGuard peer endpoint.
  * IP forwarding enabled (`net.ipv4.ip_forward = 1`).
  * IP Masquerade / NAT configured for `10.9.0.0/24` and `192.168.0.0/16`.
* **HAProxy Load Balancer (`10.0.0.117`)**:
  * Receives ingress traffic and distributes it across the backend web tier.
* **Nginx Web Server 1 (`10.0.0.82`)**: Backend Web Node 1.
* **Nginx Web Server 2 (`10.0.0.67`)**: Backend Web Node 2.

---

## Directory Structure

```text
.
├── docs/
│   └── architecture-diagram.png     # Architecture diagram
├── opnsense/
│   ├── wireguard.conf               # WireGuard peer and interface config
│   ├── firewall-rules.xml           # Port forwards & interface policies
│   └── README.md                    # OPNsense installation & configuration notes
├── vyos/
│   └── config.boot                  # VyOS router configuration
├── dnsmasq/
│   └── dnsmasq.conf                 # DNS/DHCP configuration
├── haproxy/
│   └── haproxy.cfg                  # Load balancer configuration
├── nginx/
│   ├── nginx-srv1.conf              # Nginx server 1 configuration
│   └── nginx-srv2.conf              # Nginx server 2 configuration
├── scripts/
│   ├── setup-wireguard.sh           # Automation for tunnel setup
│   └── verify-routing.sh            # Diagnostic network checks
└── README.md                        # Project documentation (this file)
# Home Lab — Network Segmentation with VLANs & pfSense

Building a segmented home network as the foundation for a security and self-hosting lab: smart-managed switches with VLANs, a pfSense firewall in front of the ISP router, and separated zones for work machines, lab servers, and entertainment devices.

> **Status:** Stable (maintained daily)
> **Tools:** Netgear smart-managed switches, pfSense (WireGuard), Windows 11, Linux endpoints (Parrot OS, Raspberry Pi OS, Proxmox VE)

> **Opsec note:** All configs here are sanitized. Real external IPs, hostnames, credentials, and anything tied to an identity have been redacted or replaced with placeholders. Values in `<angle brackets>` are examples to replace locally, not literal input.

---

## Contents

1. [Summary](#1-summary)
2. [Architecture](#2-architecture)
3. [VLAN plan](#3-vlan-plan)
4. [Switch configuration](#4-switch-configuration)
5. [pfSense configuration](#5-pfsense-configuration)
6. [WireGuard VPN](#6-wireguard-vpn)
7. [Lessons learned](#7-lessons-learned)
8. [Outcome & next steps](#8-outcome--next-steps)

---

## 1. Summary

**Objective:** Build a home lab to learn networking, security, and self-hosting hands-on.

**What it does now:** Smart-managed switches carry configured VLANs that segment the network. A pfSense firewall sits in front of the home router as a stronger defensive front. The result is a space to do office/study work *and* run security tests in isolation from everyday devices.

**Security relevance:** Network segmentation keeps devices on the same physical network from talking to each other unless explicitly allowed — the same principle used to contain blast radius in enterprise networks. It also gave me hands-on reps with switching, firewall rules, and VPN.

---

## 2. Architecture

```mermaid
flowchart TD
    I[Internet] --> M[Modem]
    M --> R[Router]
    R --> F[pfSense Firewall]
    R --> S2[Switch 2 - VLAN 20]
    S2 --> G[PS4, PS5, Nintendo Switch]
    F --> S1[Switch 1 - VLAN 10]
    S1 --> W[Windows 11]
    S1 --> P[Proxmox VE Server]
    S1 --> Pi[Raspberry Pi]
    S1 --> Pa[Parrot OS]
    
```

---

## 3. VLAN plan

Segmentation separates the devices I trust and experiment on from the entertainment gear, so a compromised or chatty console can't reach my work machines or lab servers. Sanitized example scheme:

| VLAN | Name | Purpose | Example subnet |
|---|---|---|---|
| 10 | `LAB` | Switch/firewall management, Proxmox, Kali, Raspberry Pi, VMs, Main Windows 11 workstation| `10.10.10.0/24` |
| 20 | `ENTERTAINMENT` | PS4/PS5, Nintendo Switch | `10.10.20.0/24` |

Default inter-VLAN policy: **deny**, with only the specific flows each zone needs opened explicitly.

---

## 4. Switch configuration

On the Netgear smart-managed switches (web UI), the pattern for each port group:

1. **Create the VLANs** — `Switching → VLAN → Advanced → VLAN Configuration`, add VLAN IDs `10`, `20`
2. **Assign port membership** — `VLAN Membership`: set the uplink port to the firewall/router as a **tagged** member of all VLANs (trunk); set each access port as an **untagged** member of its single VLAN.
3. **Set PVIDs** — `Port PVID Configuration`: set each access port's PVID to its VLAN ID so untagged frames land in the right VLAN.
4. **Entertainment isolation** — put Switch 2's console ports on VLAN 20 only, with no membership in VLAN 10.

> The key decision was buying switches **with VLAN capability** specifically so the entertainment center could be cut off from the work/lab machines at layer 2.
---

## 5. pfSense configuration

pfSense runs as the firewall/router between the modem and the internal network.

**Interfaces** (`Interfaces → Assignments → VLANs`): create a VLAN interface per VLAN ID on the LAN parent interface, then assign and enable each.

**DHCP** (`Services → DHCP Server`): one scope per VLAN interface, handing out that VLAN's subnet and gateway.

**Firewall rules** (`Firewall → Rules`), enforcing the deny-by-default posture:

```text
# ENTERTAINMENT (VLAN 20) — internet only, no lab/trusted access
block   ENT net  ->  TRUSTED net
block   ENT net  ->  LAB net
pass    ENT net  ->  any (internet)

# LAB (VLAN 10) — internet + reach services it needs; blocked from ENTERTAINMENT
block   LAB net  ->  ENT net
pass    LAB net  ->  any

Order matters: block rules go **above** the broad allow rules, since pfSense evaluates top-down and stops at first match.
```
## 6. WireGuard VPN

pfSense terminates a WireGuard tunnel for remote access back into the lab.

```text
VPN → WireGuard → Tunnels → Add
  - Listen port:  <WG_PORT>
  - Interface keys: generated on pfSense
  - Peer: <client public key>, allowed IPs = client tunnel /32
Firewall → Rules → WAN: pass UDP to <WG_PORT>
Firewall → Rules → WireGuard: pass tunnel subnet -> allowed internal nets
```

**Challenge:** the tunnel wasn't receiving any handshakes when first deployed. See lessons learned below.

---

## 7. Lessons learned

| Issue | What happened | Fix |
|---|---|---|
| WireGuard: no handshakes | The tunnel came up but never completed a handshake, so no traffic passed. | Opened the WAN firewall rule for the WireGuard **UDP listen port**, confirmed the endpoint/port the client used matched, and verified both peers' public keys and allowed-IPs. A handshake needs the WAN rule *and* a correct peer config on both ends. |
| Budget-paced rollout | Couldn't buy and segment everything at once. | Phased the buildout — prioritized the VLAN-capable switches and firewall first, expanded as resources and study time allowed. |
| ISP hardware compatibility | Stock ISP gear limited some options. | Learned to check hardware compatibility against the ISP's modem/router before buying. |

**What I'd do differently:** Write a bill-of-materials (tools + physical equipment) up front and spend more time deciding which capabilities the lab needs *before* buying, plus research ISP hardware compatibility earlier.

---

## 8. Outcome & next steps

A small, segmented home-lab network spanning all my devices — a single space for office/study work and for safely testing anything I want to add to the lab. It's the physical foundation the other labs (Proxmox virtualization, Pi-hole DNS, containers, Active Directory) plug into.

**Next:** tighten inter-VLAN rules further, add logging/alerting on blocked flows, and document a reproducible switch config export.

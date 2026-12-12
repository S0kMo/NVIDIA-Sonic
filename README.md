# Lab Sonic — SONiC BGP EVPN-VXLAN (NVIDIA Air)

![Lab Sonic Topology](./documentation/topology.png)

## Introduction

**Lab Sonic** is a streamlined **SONiC BGP EVPN-VXLAN** Layer-2 stretch lab built for **NVIDIA Air** (`sonic-vs-202305` + `generic/ubuntu2404`). It models a 2-spine, 3-leaf, 6-server Clos fabric designed for testing and demonstrating VXLAN overlay bridging without legacy setup clutter:

- **Underlay**: Numbered `/31` eBGP IPv4 unicast (`AS 65199` on spines, `AS 65101`–`65103` on leaves) advertising `/32` `Loopback0` VTEP addresses.
- **Overlay**: eBGP `L2VPN EVPN` (`advertise-all-vni`) with VXLAN encapsulation (`vtep` source on `Loopback0`).
- **Scope**: Layer-2 VXLAN stretch across VLAN 10 (`VNI 10`, `172.16.10.0/24`) and VLAN 20 (`VNI 20`, `172.16.20.0/24`). Inter-VLAN L3 routing is intentionally disabled.
- **SONiC Mode**: `split-unified` (`/etc/sonic/config_db.json` + `/etc/sonic/frr/frr.conf`).
- **OOB Management**: All switches and servers remain reachable on `eth0` via DHCP from `oob-mgmt-switch`, allowing automated provisioning and clean bare-bone resets from `oob-mgmt-server`.

---

## Repository Structure

```text
Lab Sonic/
├── README.md
├── automation/
│   ├── ansible.cfg
│   ├── inventories/
│   │   └── hosts
│   └── playbooks/
│       ├── README.md
│       ├── provision_lab.yml      # Provision switches + servers
│       ├── configure_sonic.yml      # Provision SONiC spines & leaves (split-unified)
│       ├── configure_servers.yml    # Provision Ubuntu 24.04 servers (ifupdown)
│       ├── reset_lab.yml            # Wipe switch & server configs for a fresh start
│       ├── reset_sonic.yml          # Reset SONiC config_db.json, frr.conf, ebtables
│       ├── reset_servers.yml        # Reset server eth1/lo:10 while keeping eth0 DHCP
│       └── config/
│           ├── leaf01..03/          # config_db.json + frr.conf
│           ├── spine01..02/         # config_db.json + frr.conf
│           └── server01..06/        # interfaces
└── documentation/
    ├── SONiC_BGP_EVPN_VXLAN.json    # NVIDIA Air simulation topology JSON
    ├── topology.dot                 # Graphviz source topology
    └── topology.svg                 # Topology diagram
```

---

## Topology & IPAM

### Devices & Credentials

| Role | Nodes | Image | Default SSH Credentials |
| :--- | :--- | :--- | :--- |
| Spine | `spine01`, `spine02` | `sonic-vs-202305` | `admin` / `YourPaSsWoRd` |
| Leaf | `leaf01`, `leaf02`, `leaf03` | `sonic-vs-202305` | `admin` / `YourPaSsWoRd` |
| Server | `server01`–`server06` | `generic/ubuntu2404` | `ubuntu` / `nvidia` |
| OOB Jump | `oob-mgmt-server` | NVIDIA Air OOB | `ubuntu` / `nvidia` |

> **Note**: Management interfaces (`eth0`) on all switches and servers obtain DHCP leases via `oob-mgmt-switch`.

### Switches (`AS`, `Loopback0` / VTEP, Underlay `/31` Links)

| Node | BGP ASN | `Loopback0` / VTEP | Air Port / SONiC Port | Interface IP | Remote Endpoint |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `spine01` | `65199` | `10.0.0.101/32` | `eth1` / `Ethernet0` | `172.16.1.0/31` | `leaf01:Ethernet8` (`172.16.1.1/31`) |
| | | | `eth2` / `Ethernet4` | `172.16.1.2/31` | `leaf02:Ethernet8` (`172.16.1.3/31`) |
| | | | `eth3` / `Ethernet8` | `172.16.1.4/31` | `leaf03:Ethernet8` (`172.16.1.5/31`) |
| `spine02` | `65199` | `10.0.0.102/32` | `eth1` / `Ethernet0` | `172.16.2.0/31` | `leaf01:Ethernet12` (`172.16.2.1/31`) |
| | | | `eth2` / `Ethernet4` | `172.16.2.2/31` | `leaf02:Ethernet12` (`172.16.2.3/31`) |
| | | | `eth3` / `Ethernet8` | `172.16.2.4/31` | `leaf03:Ethernet12` (`172.16.2.5/31`) |
| `leaf01` | `65101` | `10.0.0.1/32` | `eth1` / `Ethernet0` | Untagged `Vlan10` | `server01:eth1` |
| | | | `eth2` / `Ethernet4` | Untagged `Vlan20` | `server02:eth1` |
| `leaf02` | `65102` | `10.0.0.2/32` | `eth1` / `Ethernet0` | Untagged `Vlan10` | `server03:eth1` |
| | | | `eth2` / `Ethernet4` | Untagged `Vlan20` | `server04:eth1` |
| `leaf03` | `65103` | `10.0.0.3/32` | `eth1` / `Ethernet0` | Untagged `Vlan10` | `server05:eth1` |
| | | | `eth2` / `Ethernet4` | Untagged `Vlan20` | `server06:eth1` |

### Servers

| Host | Data Interface (`eth1`) | VLAN / VNI | Loopback Alias (`lo:10`) | Attached Leaf Port |
| :--- | :--- | :--- | :--- | :--- |
| `server01` | `172.16.10.101/24` | `Vlan10` / `VNI 10` | `192.168.255.1/32` | `leaf01:Ethernet0` (`eth1`) |
| `server02` | `172.16.20.102/24` | `Vlan20` / `VNI 20` | `192.168.255.2/32` | `leaf01:Ethernet4` (`eth2`) |
| `server03` | `172.16.10.103/24` | `Vlan10` / `VNI 10` | `192.168.255.3/32` | `leaf02:Ethernet0` (`eth1`) |
| `server04` | `172.16.20.104/24` | `Vlan20` / `VNI 20` | `192.168.255.4/32` | `leaf02:Ethernet4` (`eth2`) |
| `server05` | `172.16.10.105/24` | `Vlan10` / `VNI 10` | `192.168.255.5/32` | `leaf03:Ethernet0` (`eth1`) |
| `server06` | `172.16.20.106/24` | `Vlan20` / `VNI 20` | `192.168.255.6/32` | `leaf03:Ethernet4` (`eth2`) |

---

## Quick Start (NVIDIA Air)

1. **Import Topology**: In NVIDIA Air, create a simulation by importing [documentation/SONiC_BGP_EVPN_VXLAN.json](./documentation/SONiC_BGP_EVPN_VXLAN.json).
2. **Copy `automation/` to `oob-mgmt-server`** (or clone this repo onto `oob-mgmt-server`).
3. **Provision the entire lab**:
   ```bash
   cd automation
   ansible-playbook playbooks/provision_lab.yml
   ```
   Or deploy switches and servers separately:
   ```bash
   ansible-playbook playbooks/configure_sonic.yml
   ansible-playbook playbooks/configure_servers.yml
   ```

---

## Resetting to Bare-Bone State (Fresh Start)

Before configuring the fabric from scratch or re-running provisioning after an experiment, reset the lab back to a clean baseline while preserving `eth0` OOB DHCP access:

### Reset Everything via Ansible

Run from `oob-mgmt-server` inside `automation/`:

```bash
cd automation
ansible-playbook playbooks/reset_lab.yml
```

This runs both switch and server reset playbooks, reboots every node where configuration files were removed or restored, and waits for SSH to come back online:

- **SONiC Switches (`playbooks/reset_sonic.yml`)**:
  - Deletes `/etc/sonic/config_db.json`, `/etc/sonic/frr/frr.conf`, and `/etc/sonic/frr/bgpd.conf` (if present).
  - Restores `/etc/ebtables.filter.disabled` back to `/etc/ebtables.filter` if disabled by provisioning.
  - Reboots each switch so SONiC boots cleanly with default factory/OOB state.
- **Ubuntu Servers (`playbooks/reset_servers.yml`)**:
  - Flushes data-plane and loopback alias addresses (`eth1` and `lo:10`).
  - Resets `/etc/network/interfaces` (if present) back to `lo` + `eth0 inet dhcp`.
  - Reboots each server while keeping OOB management intact.

### Reset Switches or Servers Individually

```bash
cd automation

# Reset SONiC spines & leaves only
ansible-playbook playbooks/reset_sonic.yml

# Reset Ubuntu servers only
ansible-playbook playbooks/reset_servers.yml
```

Once the reset finishes and all nodes are back online, the lab is at a bare-bone baseline ready for manual configuration or automated deployment:

```bash
ansible-playbook playbooks/provision_lab.yml
```

---

## Verification Commands

### Data-Plane Connectivity (from `server01`)
```bash
# Same-VLAN L2 stretch (VLAN 10 / VNI 10) -> should succeed
ping -c 3 172.16.10.103
ping -c 3 172.16.10.105

# Different VLAN (VLAN 20 / VNI 20) -> should fail (L2-only stretch)
ping -c 3 172.16.20.102
```

### Control-Plane & VXLAN State (on `leaf01`)
```bash
show ip bgp summary
show bgp l2vpn evpn
show evpn vni
show vxlan tunnel
show vxlan remotevtep
show mac
show runningconfiguration bgp
```
## Credits

This lab is adapted from the NVIDIA Cumulus Consulting SONiC EVPN-VXLAN demo repository:

- NVIDIA — [cumulus-consulting/goldenturtle/sonic-demo-evpn-vxlan](https://gitlab.com/cumulus-consulting/goldenturtle/sonic-demo-evpn-vxlan/-/tree/main)

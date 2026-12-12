# Playbooks

These playbooks provision the SONiC BGP EVPN-VXLAN lab in NVIDIA Air and reset the environment for a fresh start.

Run playbooks from the `automation/` directory so `ansible.cfg` and `inventories/hosts` are picked up automatically:

```bash
cd automation
ansible-playbook playbooks/provision_lab.yml
```

## Provisioning

### `provision_lab.yml`
Runs `configure_sonic.yml` followed by `configure_servers.yml` to deploy the full lab in one command.

### `configure_sonic.yml`
Configures the SONiC spine and leaf switches in [split-unified](https://github.com/sonic-net/sonic-buildimage/blob/master/src/sonic-yang-models/yang-models/sonic-device_metadata.yang#L58) mode (`config_db.json` + single `/etc/sonic/frr/frr.conf`), sets `eth[1-9]` MTU to `9238`, disables `/etc/ebtables.filter`, and reloads SONiC configuration. You can rerun it safely, though it overwrites switch config files.

### `configure_servers.yml`
Configures the Ubuntu servers (`server01`–`server06`) by installing `ifupdown`, removing `netplan.io`, copying each host's `/etc/network/interfaces`, and rebooting.

## Reset / Fresh Start

### `reset_lab.yml`
Runs `reset_sonic.yml` followed by `reset_servers.yml` to wipe lab configuration across both switches and servers for a clean start.

### `reset_sonic.yml`
Removes `/etc/sonic/config_db.json`, `/etc/sonic/frr/frr.conf`, and any leftover `/etc/sonic/frr/bgpd.conf` on `spine` and `leaf` switches, restores `/etc/ebtables.filter` if previously disabled, and reboots the switches.

### `reset_servers.yml`
Flushes `eth1` and `lo:10` addresses and resets `/etc/network/interfaces` on `server01`–`server06` to a minimal `lo` + `eth0` DHCP OOB baseline (keeping management SSH access intact), then reboots.

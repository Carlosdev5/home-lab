# Home Lab: "The Branch at Home"

A small virtual bank branch built at home to practice for CompTIA A+, Network+ and Security+, documented one lab at a time.

**Status (Dec 6, 2026):** server built, Proxmox VE installed and updated, managed switch configured with a separate lab VLAN, first virtual machine (Ubuntu 26.04.1 LTS) installed, updated and snapshotted.

---

## Hardware

| Part | Model | Notes |
|---|---|---|
| Server | Lenovo ThinkCentre M90q Tiny | Intel Core i5-10500T (6 cores / 12 threads), 32 GB RAM, 1 TB Samsung NVMe SSD, Intel I219-LM Gigabit NIC |
| Switch | TP-Link TL-SG108E v6 | 8-port Gigabit Easy Smart switch with 802.1Q VLANs, firmware 1.0.0 Build 20250710 |
| UPS | APC Back-UPS BN450M | 450 VA / 255 W, 4 battery-backed outlets and 2 surge-only outlets |
| Cabling | Cat6 patch cables, RJ45 crimp kit | Crimper, stripper and cable tester |
| Router | ISP-provided eero behind a fiber ONT | Home network gateway and DHCP server |

## Network

```mermaid
flowchart LR
    NET((Internet)) --> ONT[ISP fiber ONT]
    ONT --> RTR[ISP router - eero<br/>192.168.4.1]
    RTR -- "port 1" --> SW[TP-Link TL-SG108E<br/>802.1Q VLANs]
    SW -- "port 2 - VLAN 1" --> PVE[Proxmox VE 9.3<br/>Lenovo M90q<br/>192.168.7.200]
    SW -. "ports 7-8 - VLAN 20 LAB" .-> LAB[Isolated lab ports]
    PC[Admin PC - Wi-Fi] -. "HTTPS 8006" .-> PVE
    UPS[APC BN450M UPS] -. "power" .-> PVE
    UPS -. "power" .-> SW
    PVE --> VM100[VM 100 - UBUNTU]
```

| Device | Network | Address |
|---|---|---|
| ISP router (eero) | Home LAN 192.168.4.0/22 (255.255.252.0, 1,022 usable hosts) | 192.168.4.1 (gateway, DHCP, DNS) |
| Proxmox VE host `pve.home.arpa` | Bridge `vmbr0` on the home LAN | 192.168.7.200/22 (static) |
| TL-SG108E switch | Home LAN, managed from VLAN 1 | DHCP (192.168.4.164 at setup) |
| VM 100 UBUNTU | `vmbr0` | DHCP (192.168.4.165 at setup, reported by the QEMU guest agent) |

### Switch VLANs

| VLAN | Name | Member ports (untagged) | PVID |
|---|---|---|---|
| 1 | Default | 1-6 | 1 |
| 20 | LAB | 7-8 | 20 |

## Software

- **Hypervisor:** Proxmox VE 9.3.1 (Type 1 hypervisor based on Debian 13 "Trixie"), kernel 7.0.14-32-pve after updates.
- **Boot:** UEFI with Secure Boot.
- **Storage:** ext4 root volume for the OS and ISO images (`local`), LVM-thin pool for VM disks (`local-lvm`), 8 GiB swap.
- **Management:** web interface on HTTPS port 8006 with a self-signed certificate.

---

## Lab 2: Build the server and install Proxmox VE (Dec 6, 2026)

1. Confirmed Intel VT-x and VT-d were enabled in the BIOS (F1).
2. Created a bootable USB drive from the Proxmox VE 9.3 ISO with balenaEtcher and booted it from the F12 boot menu (UEFI).
3. Installed Proxmox VE on the NVMe drive (ext4) with a static IP (192.168.7.200/22), gateway and DNS 192.168.4.1, hostname `pve.home.arpa`, time zone America/New_York.
4. Moved the server next to the router. The server and the switch are powered from the UPS battery-backed outlets.
5. Logged in to the web interface at `https://192.168.7.200:8006` as `root@pam`.
6. Disabled the enterprise repositories (`pve-enterprise` and Ceph enterprise), added the `pve-no-subscription` repository, then ran Refresh and Upgrade.
7. Rebooted to load the new kernel (7.0.14-32-pve) and confirmed it on the node summary.

## Lab 3: Switch and VLANs (Dec 6, 2026)

1. Connected the router to switch port 1 and the server to port 2. Both links came up at 1000 Mbps full duplex.
2. Found the switch IP without access to the router admin app: installed `arp-scan` on the Proxmox host and ran `arp-scan -I vmbr0 --localnet`. The switch showed as "(Unknown)", so I looked up its MAC prefix (OUI) 28:91:04 online: it belongs to TP-Link Systems Inc. and was registered in May 2026, newer than the local OUI database. Confirmed it on the switch System Info page.
3. Logged in to the switch web interface and changed the default admin password.
4. Checked Monitoring > Port Statistics: ports 1 and 2 at 1000Full with 0 bad packets. Packets received on port 1 almost matched packets sent on port 2, which was the switch forwarding the Proxmox update download from the router to the server.
5. Enabled 802.1Q VLAN, created VLAN 20 "LAB" with ports 7-8 untagged, set their PVID to 20, and removed them from VLAN 1.
6. Tested the segmentation: with the server cable moved to port 7, the Proxmox web interface was unreachable from my PC. Moving it back to port 2 restored access.
7. Backed up the switch configuration to a file.

**To do:** terminate a Cat6 cable with the T568B standard and check it with the cable tester.

## Lab 4: First virtual machines (in progress: Ubuntu done, Windows 11 next)

1. Downloaded the Ubuntu Desktop 26.04.1 LTS ISO straight to Proxmox storage with "Download from URL", without going through my PC.
2. Created VM 100 "UBUNTU": 2 vCPUs (CPU type `host`), 6 GiB RAM, 32 GiB disk on `local-lvm` (VirtIO SCSI, discard and SSD emulation on), VirtIO network card on `vmbr0`.
3. Installed Ubuntu from the Proxmox console (clean install). Skipped Ubuntu Pro and turned off location services, since the lab VM doesn't need them.
4. Updated it from the terminal (`sudo apt update`, `sudo apt full-upgrade -y`) and installed `qemu-guest-agent`, so Proxmox can see the VM's IP address and shut it down cleanly.
5. Powered it off, enabled the QEMU Guest Agent option in Proxmox and took a "clean" snapshot named `limpia`.
6. Started it again: the summary showed its IPv4 address from DHCP (192.168.4.165) and an IPv6 link-local address (fe80::).

**Next:** create the Windows 11 Enterprise evaluation VM (UEFI/OVMF, TPM 2.0, Intel E1000 network card) and take its clean snapshot.

---

## Troubleshooting log

| Problem | Cause | Fix |
|---|---|---|
| "Update package database" task failed | A fresh install points to the enterprise repositories, which return 401 Unauthorized without a subscription | Disabled the enterprise repositories and added the no-subscription repository |
| Early task timestamps were about 7 hours behind | The hardware clock was off and the server had no network during its first boot | NTP (chrony) corrected the clock once the server was online |
| `arp-scan -I vmbr0 -- localnet` returned "No hosts to process" | The space after `--` made `localnet` look like a hostname | Ran `arp-scan -I vmbr0 --localnet` (no space) |
| The switch showed as "(Unknown)" in arp-scan | The local OUI database was older than TP-Link's new MAC prefix | Looked up the OUI online and confirmed the MAC on the switch |
| The router could not be added to my eero app ("already registered") | The router belongs to an eero network I don't own | Did not factory reset it, since that would take the whole home offline; used arp-scan instead of the router's client list |

## Concepts practiced

- **Hardware and virtualization:** CPU cores vs threads (hyperthreading), VT-x and VT-d, Type 1 hypervisor, UEFI and Secure Boot, clean OS install, thin-provisioned virtual disks, guest agents, snapshots vs backups.
- **Networking:** static IP vs DHCP, subnetting (/22), default gateway, ARP, MAC addresses and OUIs, 802.1Q VLANs, untagged ports and PVID, speed and duplex, NTP (UDP 123), HTTPS on a non-standard port (8006 instead of 443), IPv6 link-local addresses.
- **Linux:** package management with `apt`, running commands as administrator with `sudo`.
- **Security and operations:** changing default credentials, self-signed certificates, network segmentation, patch management, turning off services that aren't needed, UPS power protection.

---

## Roadmap

| Lab | Topic |
|---|---|
| L1 | PC components, Wi-Fi network and Wireshark captures (DHCP, DNS, TCP handshake) |
| L5 | OPNsense firewall for the branch network 10.10.10.0/24 |
| L6 | Users, groups and NTFS/share permissions |
| L7 | Command line and scripts (CMD, PowerShell, Bash) |
| L8 | Tools, recovery and backups |
| L9 | Malware removal and browser security |
| L10-L11 | Active Directory (Windows Server 2025, domain `lab.local`) |
| L12 | Kali Linux and Nmap |
| L13 | Wazuh SIEM |
| L14 | Hardening Windows and rescanning |
| L15 | Attack and detection |
| L16 | Cryptography and phishing |
| L17 | GLPI service desk |

### Planned branch network

| VM | Network | IP | RAM |
|---|---|---|---|
| OPNSENSE | WAN on `vmbr0`, LAN on `vmbr1` | LAN 10.10.10.1 | 2 GB |
| DC01 (Windows Server 2025) | `vmbr1` | 10.10.10.10 | 4 GB |
| WAZUH | `vmbr1` | 10.10.10.20 | 6 GB |
| GLPI | `vmbr1` | 10.10.10.30 | 2 GB |
| WIN11, UBUNTU, KALI | `vmbr1` | DHCP 10.10.10.100-200 | 4, 6 and 2 GB |

Rule: never more than 28 GB of RAM running at the same time.

---

## Screenshots

**First login: the update task failed because of the enterprise repository**
![First login](images/01-proxmox-first-login-apt-error.png)

**No-subscription repository enabled**
![Repositories](images/02-proxmox-no-subscription-repo.png)

**Upgrade complete, kernel update installed**
![Upgrade](images/03-proxmox-upgrade-complete.png)

**Node summary after the reboot (kernel 7.0.14-32-pve, Secure Boot)**
![Node summary](images/04-proxmox-node-summary.png)

**Switch System Info (MAC address hidden)**
![Switch system info](images/05-switch-system-info.png)

**Port statistics: 1000Full, no bad packets**
![Port statistics](images/06-switch-port-statistics.png)

**802.1Q VLANs: VLAN 1 on ports 1-6, VLAN 20 LAB on ports 7-8**
![VLANs](images/07-switch-8021q-vlans.png)

**PVID 20 on ports 7 and 8**
![PVID](images/08-switch-pvid.png)

**VM 100 UBUNTU running**
![Ubuntu VM](images/09-ubuntu-vm-summary.png)

**Ubuntu 26.04.1 LTS installer in the Proxmox console**
![Ubuntu installer](images/10-ubuntu-installer.png)

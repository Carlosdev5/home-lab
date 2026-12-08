# Home Lab: "The Branch at Home"

A small virtual bank branch built at home to practice for CompTIA A+, Network+ and Security+, documented one lab at a time.

**Status (Dec 8, 2026):** Labs 1, 2 and 4 done, and Lab 3 done except the cable termination. Proxmox VE runs the first two virtual machines (Ubuntu 26.04.1 LTS and Windows 11 Enterprise evaluation), and the managed switch has a separate lab VLAN.

---

## Hardware

| Part | Model | Notes |
|---|---|---|
| Server | Lenovo ThinkCentre M90q Tiny | Intel Core i5-10500T (6 cores / 12 threads), 32 GB RAM, 1 TB Samsung NVMe SSD, Intel I219-LM Gigabit NIC |
| Switch | TP-Link TL-SG108E v6 | 8-port Gigabit Easy Smart switch with 802.1Q VLANs, firmware 1.0.0 Build 20250710 |
| UPS | APC Back-UPS BN450M | 450 VA / 255 W, 4 battery-backed outlets and 2 surge-only outlets |
| Cabling | Cat6 patch cables, RJ45 crimp kit | Crimper, stripper and cable tester |
| Router | ISP-provided eero behind a fiber ONT | Home network gateway and DHCP server |
| Admin PC | Custom-built desktop | AMD Ryzen 9 5950X, 64 GB RAM, Windows 11 Pro. Connects over Wi-Fi and manages the lab from the browser (details in Lab 1) |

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
    PVE --> VM101[VM 101 - WIN11]
```

| Device | Network | Address |
|---|---|---|
| ISP router (eero) | Home LAN 192.168.4.0/22 (255.255.252.0, 1,022 usable hosts) | 192.168.4.1 (gateway, DHCP, DNS) |
| Proxmox VE host `pve.home.arpa` | Bridge `vmbr0` on the home LAN | 192.168.7.200/22 (static) |
| TL-SG108E switch | Home LAN, managed from VLAN 1 | DHCP (192.168.4.164 at setup) |
| VM 100 UBUNTU | `vmbr0` | DHCP (192.168.4.165 at setup, reported by the QEMU guest agent) |
| VM 101 WIN11 | `vmbr0` | DHCP (192.168.4.166 at setup, checked with `ipconfig`) |
| Admin PC | Home LAN over Wi-Fi | DHCP (192.168.4.30 during Lab 1) |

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

## Lab 1: My PC, home Wi-Fi and Wireshark (Dec 8, 2026)

This lab uses only my own PC and phone, before touching the lab equipment.

### PC hardware

Checked with Task Manager (Performance tab), `msinfo32` and `tpm.msc`:

| Component | Details |
|---|---|
| CPU | AMD Ryzen 9 5950X, 16 cores / 32 threads. Hardware virtualization is enabled: msinfo32 detects a hypervisor and virtualization-based security is running |
| RAM | 64 GB DDR4 at 2666 MT/s, 2 of 4 DIMM slots used |
| Storage | Samsung 980 PRO 1 TB NVMe SSD (system disk) and WD Blue SN570 1 TB NVMe SSD (not formatted) |
| GPU | NVIDIA GeForce RTX 4070, 12 GB |
| Motherboard | ASUS ROG Crosshair VIII Dark Hero |
| Firmware | AMI BIOS 4201 (April 26, 2022), UEFI mode, Secure Boot off |
| TPM | TPM 2.0, AMD firmware TPM (fTPM), ready for use |
| Wi-Fi | Intel Wi-Fi 6 AX200 (802.11ax), DHCP address 192.168.4.30 |
| OS | Windows 11 Pro |

Findings:

- msinfo32 shows the system model as "System Product Name" because this is a custom-built PC. The real model is the motherboard.
- Secure Boot is off. I'll turn it on in the UEFI settings after saving the BitLocker recovery key, because changing Secure Boot can trigger BitLocker recovery.
- The second SSD has no formatted volume, so it isn't being used. I'll check what's on it before initializing it.
- The RAM runs at 2666 MT/s. If the modules are rated faster, enabling DOCP (AMD's version of XMP) in the UEFI settings will run them at their rated speed.

### Wireshark captures

1. Installed Wireshark 5.0.0 (Windows x64) with Npcap 1.89. Left out USBPcap, since I don't need to capture USB traffic.
2. **DHCP:** started a capture on the Wi-Fi adapter, ran `ipconfig /release "Wi-Fi"` and `ipconfig /renew "Wi-Fi"` from an elevated Command Prompt and filtered by `dhcp`. After the Release came the full DORA exchange: Discover and Request from 0.0.0.0 to the broadcast address 255.255.255.255 (the PC had no IP yet), and Offer and ACK from the router (192.168.4.1). All four share the same transaction ID, and the router gave back the same address, 192.168.4.30. A later unicast Request/ACK pair with a different transaction ID was a lease renewal. DHCP uses UDP port 67 on the server and 68 on the client.
3. **DNS:** ran `nslookup example.com` and filtered by `dns.qry.name == "example.com"`. The PC asked its DNS server, the router, for an A record (IPv4) and an AAAA record (IPv6). Each response carried the same ID as its query and arrived in 9 ms. nslookup labeled the answer "non-authoritative" because it came from the router, not from example.com's own name servers. The queries went from a random high port on the PC to UDP port 53.
4. **TCP handshake:** filtered by `tcp.port == 80` and opened `http://neverssl.com`. The PC sent a SYN to the site (34.223.124.45) but never got a SYN-ACK back, so Windows retransmitted it after 1, 2, 4 and 8 seconds and the page never loaded. To find out whether the problem was my network or the site, I ran `curl http://example.com`. This time the full three-way handshake appeared (SYN, SYN-ACK 7 ms later, ACK), then `GET /` and `HTTP/1.1 200 OK`, and both sides closed the connection with FIN. Port 80 worked, so the problem was on the site's side.
5. **HTTP vs HTTPS:** Follow > HTTP Stream on the plain HTTP request showed everything in clear text: the request (`GET /`, `Host`, `User-Agent: curl`), the response headers (served by Cloudflare from Miami, according to the `CF-RAY` header) and the whole HTML page. Then I ran `curl https://example.com`, filtered by `tls.handshake.extensions_server_name == "example.com"` and used Follow > TCP Stream. Everything was encrypted except the server name (SNI) and the protocol (`http/1.1`, ALPN) in the TLS Client Hello. Someone in the middle can see which site I visited, but not what I sent or received.
6. The same capture also showed DNS queries from other programs (some answered with CNAME aliases that point to CDN servers), IPv6 link-local traffic between the PC and a network printer, an OCSP certificate check over plain HTTP, and a connection closed with RST instead of FIN.
7. Stopped the capture without saving the file, because it held all my traffic from those minutes. The screenshots below show only the packets that matter, without MAC addresses.

### Phone security (iPhone)

All of these were already enabled:

- Passcode and Face ID
- Stolen Device Protection
- Auto-Lock
- iCloud Backup
- Find My iPhone, to locate the phone and erase it remotely if it's lost or stolen
- Camera and location access only for the apps that need them, with location set to "While Using" instead of "Always"
- Automatic iOS updates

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

## Lab 4: First virtual machines (Dec 6 and 7, 2026)

### Ubuntu 26.04.1 LTS (VM 100)

1. Downloaded the Ubuntu Desktop 26.04.1 LTS ISO straight to Proxmox storage with "Download from URL", without going through my PC.
2. Created VM 100 "UBUNTU": 2 vCPUs (CPU type `host`), 6 GiB RAM, 32 GiB disk on `local-lvm` (VirtIO SCSI, discard and SSD emulation on), VirtIO network card on `vmbr0`.
3. Installed Ubuntu from the Proxmox console (clean install). Skipped Ubuntu Pro and turned off location services, since the lab VM doesn't need them.
4. Updated it from the terminal (`sudo apt update`, `sudo apt full-upgrade -y`) and installed `qemu-guest-agent`, so Proxmox can see the VM's IP address and shut it down cleanly.
5. Powered it off, enabled the QEMU Guest Agent option in Proxmox and took a "clean" snapshot named `limpia`.
6. Started it again: the summary showed its IPv4 address from DHCP (192.168.4.165) and an IPv6 link-local address (fe80::).

### Windows 11 Enterprise evaluation (VM 101)

1. Downloaded the Windows 11 Enterprise 90-day evaluation ISO from the Microsoft Evaluation Center and stored it on `local`.
2. Created VM 101 "WIN11" to meet the Windows 11 requirements: machine type q35, OVMF (UEFI) firmware with an EFI disk and pre-enrolled Secure Boot keys, a virtual TPM 2.0, 2 vCPUs, 4 GiB RAM, a 64 GiB SATA disk on `local-lvm` (discard and SSD emulation on) and an Intel E1000 network card on `vmbr0`. I chose SATA and E1000 over VirtIO because Windows has built-in drivers for them, so no extra driver disk was needed.
3. Missed the "Press any key to boot from CD or DVD" prompt and landed in the UEFI boot menu, so I started the installer from the DVD-ROM entry there (see the troubleshooting log).
4. Installed Windows 11 on the empty 64 GiB disk.
5. During setup, used "Sign-in options > Domain join instead" to create a local administrator account (`labadmin`) instead of signing in with a Microsoft account, and turned off the optional privacy settings.
6. Installed all available Windows updates.
7. Checked the network with `ipconfig`: DHCP address 192.168.4.166, mask 255.255.252.0 (/22), gateway 192.168.4.1 and an IPv6 link-local address.
8. Set the time zone to Eastern Time, since setup had left it on Pacific Time, and synced the clock with "Sync now" (NTP).
9. Shut Windows down from inside the guest, removed the installation ISO from the CD/DVD drive and took a clean snapshot named `limpia`.

---

## Troubleshooting log

| Problem | Cause | Fix |
|---|---|---|
| "Update package database" task failed | A fresh install points to the enterprise repositories, which return 401 Unauthorized without a subscription | Disabled the enterprise repositories and added the no-subscription repository |
| Early task timestamps were about 7 hours behind | The hardware clock was off and the server had no network during its first boot | NTP (chrony) corrected the clock once the server was online |
| `arp-scan -I vmbr0 -- localnet` returned "No hosts to process" | The space after `--` made `localnet` look like a hostname | Ran `arp-scan -I vmbr0 --localnet` (no space) |
| The switch showed as "(Unknown)" in arp-scan | The local OUI database was older than TP-Link's new MAC prefix | Looked up the OUI online and confirmed the MAC on the switch |
| The router could not be added to my eero app ("already registered") | The router belongs to an eero network I don't own | Did not factory reset it, since that would take the whole home offline; used arp-scan instead of the router's client list |
| The Windows VM stopped at the UEFI boot menu instead of the installer | The "Press any key to boot from CD or DVD" prompt only waits a few seconds; with no key pressed and an empty disk, the firmware fell back to its boot menu | Selected "UEFI QEMU DVD-ROM" in the boot menu and pressed a key at the prompt |
| Shutdown, Reboot and Reset failed with "VM quit/powerdown failed" and "can't lock file" | Shutdown and Reboot ask the guest OS to shut down, but no OS was running yet to answer, so they timed out. Proxmox runs one task per VM at a time, so the commands sent in the meantime found the VM locked | Stopped the pending task, started the installer from the console, and after setup shut Windows down from inside the guest |
| The Windows clock was 3 hours behind, and 3 hours ahead after changing the time zone | Setup left the time zone on Pacific Time. Proxmox starts Windows VMs with the hardware clock (RTC) in the host's local time, and Windows read that Eastern time as Pacific time, so its clock ran 3 hours ahead once the time zone was fixed | Set the time zone to Eastern Time and synced the clock with "Sync now" (NTP) |
| `http://neverssl.com` never loaded | Wireshark showed my SYN to the site retransmitted after 1, 2, 4 and 8 seconds with no SYN-ACK: the server wasn't answering on port 80 | Tested a second site with `curl http://example.com`. The handshake completed, so my network and port 80 were fine and the problem was on the site's side |

## Concepts practiced

- **Hardware and virtualization:** CPU cores vs threads (hyperthreading), VT-x and VT-d, Type 1 hypervisor, UEFI and Secure Boot, clean OS install, thin-provisioned virtual disks, guest agents, snapshots vs backups, Windows 11 requirements (UEFI, Secure Boot, TPM 2.0), emulated devices (SATA, Intel E1000) vs paravirtualized VirtIO devices, UEFI boot menu, reading system specs with Task Manager, msinfo32 and tpm.msc, firmware TPM (fTPM) vs a discrete TPM chip, NVMe SSDs, RAM speed (MT/s) and DOCP/XMP, Wi-Fi 6 (802.11ax).
- **Networking:** static IP vs DHCP, subnetting (/22), default gateway, ARP, MAC addresses and OUIs, 802.1Q VLANs, untagged ports and PVID, speed and duplex, NTP (UDP 123), HTTPS on a non-standard port (8006 instead of 443), IPv6 link-local addresses, checking an IP configuration with `ipconfig`, packet capture and display filters in Wireshark, DHCP DORA (UDP 67/68), broadcast vs unicast, DNS queries and records (A, AAAA, CNAME) on UDP 53, the TCP three-way handshake, closing a connection with FIN vs RST, TCP retransmissions and exponential backoff, HTTP (TCP 80) vs HTTPS (TCP 443), TLS Client Hello and SNI.
- **Linux:** package management with `apt`, running commands as administrator with `sudo`.
- **Windows:** local account vs Microsoft account, domain join (concept), privacy settings during setup, Windows Update, shutting down from inside the guest vs forcing a stop, time zones and the hardware clock (RTC).
- **Security and operations:** changing default credentials, self-signed certificates, network segmentation, patch management, turning off services that aren't needed, UPS power protection, mobile device security (screen lock, biometrics, remote wipe, locator app, backups, OS updates), isolating a problem by testing a second site, not sharing capture files that hold personal traffic.

---

## Roadmap

| Lab | Topic |
|---|---|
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

### Lab 1

**System Information (msinfo32), computer and user names hidden**
![System Information](images/11-pc-msinfo32.png)

**TPM 2.0 ready for use (AMD firmware TPM)**
![TPM](images/12-pc-tpm.png)

**DHCP: Release, then Discover, Offer, Request and ACK with the same transaction ID**
![DHCP DORA](images/13-wireshark-dhcp-dora.png)

**DNS: A and AAAA queries for example.com and their responses**
![DNS](images/14-wireshark-dns-example-com.png)

**No answer from neverssl.com: SYN retransmissions after 1, 2, 4 and 8 seconds**
![SYN retransmissions](images/15-wireshark-syn-retransmissions.png)

**Three-way handshake with example.com, then GET /, 200 OK and FIN**
![TCP handshake](images/16-wireshark-tcp-handshake.png)

**HTTP: the request and the page in clear text**
![HTTP stream](images/17-wireshark-http-stream.png)

**HTTPS: the same page encrypted, only the server name and http/1.1 are readable**
![TLS stream](images/18-wireshark-tls-stream.png)

### Lab 2

**First login: the update task failed because of the enterprise repository**
![First login](images/01-proxmox-first-login-apt-error.png)

**No-subscription repository enabled**
![Repositories](images/02-proxmox-no-subscription-repo.png)

**Upgrade complete, kernel update installed**
![Upgrade](images/03-proxmox-upgrade-complete.png)

**Node summary after the reboot (kernel 7.0.14-32-pve, Secure Boot)**
![Node summary](images/04-proxmox-node-summary.png)

### Lab 3

**Switch System Info (MAC address hidden)**
![Switch system info](images/05-switch-system-info.png)

**Port statistics: 1000Full, no bad packets**
![Port statistics](images/06-switch-port-statistics.png)

**802.1Q VLANs: VLAN 1 on ports 1-6, VLAN 20 LAB on ports 7-8**
![VLANs](images/07-switch-8021q-vlans.png)

**PVID 20 on ports 7 and 8**
![PVID](images/08-switch-pvid.png)

### Lab 4

**VM 100 UBUNTU running**
![Ubuntu VM](images/09-ubuntu-vm-summary.png)

**Ubuntu 26.04.1 LTS installer in the Proxmox console**
![Ubuntu installer](images/10-ubuntu-installer.png)

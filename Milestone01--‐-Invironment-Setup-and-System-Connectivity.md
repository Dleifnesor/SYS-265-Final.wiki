---
# Network Environment:

<img width="1036" height="579" alt="Screen Shot 2026-04-02 at 3 07 27 PM" src="https://github.com/user-attachments/assets/e5c8dc61-1f21-4133-8fa9-95535d4a6596" />

### Initial environment setup/configuration: 

Accounts, system hostnames, IP addresses, domain creation, network connectivity, DNS, and DHCP.

Services were not required to be installed to meet the milestone, however docker + ansible on their relevant systems were installed.

---
## Firewall (fw01)
### Final config:
- System: pfsense firewall
- Hostname: fw01
- LAN IP address: 172.16.1.2
- WAN IP address: 10.0.17.25
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
ex

---
## AD Server (dc01)
### Final config:
- OS: Windows Server 2022 Core
- Hostname: dc01
- IP address: 172.16.1.12
- Domain: grok.local
- Domain admin: grok\administrator
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
ex

#
### Configure DNS
ex

#
### Redundant AD Server (dc02)
### Final Config:
- OS: Windows Server 2022 Core
- Hostname: dc02
- IP address: 172.16.1.13
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
See: [Setting up redundant AD](https://github.com/Dleifnesor/SYS-265-Final/wiki/Setting-up-redundant-AD-on-DC02)

---
## AD Management Server (mgmt01)
### Final Config:
- OS: Windows Server 2022 GUI
- Hostname: mgmt01
- IP address: 172.16.1.14
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
ex

---
## DHCP Management Server (mgmt02)
### Final Config:
- OS: Ubuntu Server 24.04.02 Noble
- Hostname: mgmt02
- IP address: 172.16.1.16
- Network connectivity: Yes
- DNS resolving: Yes
- Local Admin: grok-adm

### Setup:
ex

---
## DHCP Server (dhcp01)
### Final Config:
- OS: Ubuntu Server 24.04.02 Noble
- Hostname: dhcp01
- IP address: 172.16.1.10
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
ex

#
### Redundant DHCP Server (dhcp02)
### Final Config:
- OS: Ubuntu Server 24.04.02 Noble
- Hostname: dhcp02
- IP address: 172.16.1.11
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
ex

---
## Worksations (w01 + w02)
### w01 Final Config:
- OS: Windows 11
- Hostname: w01
- IP address: Configured Through DHCP
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
ex

### w02 Final Config:
- OS: Windows 11
- Hostname: w02
- IP address: Configured Through DHCP
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
ex

---
## File servers (dfs01 + dfs02)
### dfs01 Final Config:
- OS: Windows Server 2022 Core
- Hostname: dfs01
- IP address: 172.16.1.90
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
ex

### dfs02 Final Config:
- OS: Windows Server 2022 Core
- Hostname: dfs02
- IP address: 172.16.1.91
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
ex

---
## CMS Server (docker01)
### Final Config:
- OS: Ubuntu Server 24.04.02 Noble
- Hostname: docker01
- IP address: 172.16.1.5
- Network connectivity: Yes
- DNS resolving: Yes
- Local admin: deployer

### Setup:
ex

---
## Utility Server (util01)
### Final Config:
- OS: Ubuntu Server 24.04.02 Noble
- Hostname: util01
- IP address: 172.16.1.15
- Network connectivity: Yes
- DNS resolving: Yes
- Local Admin: deployer

### Setup:
ex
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
- Boot VM, select option 2 to set up the WAN IP address. Pick 1 (WAN). Reply 'n' to configure interface via DHCP.
- Enter assigned WAN IP address (mine is 10.0.17.25). Subnet bit count = 24.
- Enter AN IPv4 upstream gateway address. It should be set as the default gateway.
- Reply 'n' to configuring IPv6 address, enabling DHCP server on WAN, and reverting to HTTP as the WebConfigurator protocol.
- Select option 2 again to set up the LAN IP addresss. Pick 2 (LAN). Reply 'n' to configure interface via DHCP.
- Enter 172.16.1.2 as the LAN IP address. Subnet bit count = 24.
- Test connectivity by selecting 8, and pinging google.com (ping -c 4 google.com).

Set up pfsense:
- Search for 172.16.1.2 on a browser to bring up the pfsense gui.
- Sign in and add hostname (fw01), domain (grok.local), set time zone to etc, and uncheck block private networks from entering via WAN.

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
Set up the following configuration in sconfig:
- Select option 2 for computer name, change computer name to dc01, restart.
- Select option 8 for network settings > network adapter > set network adapter address > set a static ip address of 172.16.1.12 > network mask of 255.255.255.0 > 172.16.1.2 for default gateway.
- Select option 8 again > network adapter > preferred DNS server > set as 172.16.1.2.
- Select 15 to open a powershell CLI. Run the following commands:
~~~
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName grok.local
~~~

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
Open powershell and run sconfig, then set up the following configuration:
- Select option 2 for computer name, change computer name to mgmt01, restart.
- After restart, open sconfig again and select option 5 for update setting > manual.
- Select option 8 for network settings > network adapter > set network adapter address > set a static ip address of 172.16.1.14 > network mask of 255.255.255.0 > 172.16.1.2 for default gateway.
- Select option 8 again > network adapter > preferred DNS server > 172.16.1.12
- Restart server, After restart, open sconfig.
- Select 1 for change domain > join grok.local domain > specify authorized user as grok\administrator
- Open server manager > manage > add roles and features > features > RSAT > RAT > File Services Tools
- After installing features, add dc01 to the list of managed servers. Right click on All Servers > Add Servers > type "dc" and click "find now" > double click dc01 > Now dc02 is in All Servers.

#
### Configure DNS
- Go to DNS > right click ad01 > DNS manager > new reverse lookup zone.
- Keep defaults, fill in 172.16.1 for network ID.
- Forward lookup zones > add host > create new A records and associated PTR records for all hosts:
<img width="544" height="379" alt="Screen Shot 2026-04-03 at 1 32 10 AM" src="https://github.com/user-attachments/assets/3b9fb5bc-8e53-4aa6-8546-cef66c9b684c" />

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
- Set up local admin account: grok-adm, add to sudo group.

`sudo nano /etc/netplan/50-cloud-init.yaml`

<img width="592" height="235" alt="Screen Shot 2026-04-03 at 1 06 36 AM" src="https://github.com/user-attachments/assets/85f89ea3-91cb-4e80-b39d-732dc26320c9" />

`sudo netplan apply`

Set the system hostname:

`sudo hostnamectl set-hostname mgmt02`

`sudo nano /etc/hosts`

Update the file with your new hostname: (`Ubuntu >> mgmt02`)

`sudo nano /etc/cloud/cloud.cfg`

Update the file so preserve_hostname is set to true:

<img width="430" height="33" alt="Screen Shot 2026-02-08 at 7 25 19 PM" src="https://github.com/user-attachments/assets/eaad5e5f-ed70-4977-a3b3-dbf7c74fc478" />

sudo nano /etc/systemd/resolved.conf then add DNS and domain under [resolve]:

<img width="593" height="338" alt="Screen Shot 2026-04-03 at 1 11 18 AM" src="https://github.com/user-attachments/assets/953e89dc-b8c6-40c1-8b2c-6c4e2ff9b24e" />

`sudo systemctl restart systemd-resolved`

`sudo systemctl reboot`

---
## DHCP Server (dhcp01)
### Final Config:
- OS: Ubuntu Server 24.04.02 Noble
- Hostname: dhcp01
- IP address: 172.16.1.10
- Network connectivity: Yes
- DNS resolving: Yes
- Local Admin: grok-adm

### Setup:
- Set up local admin account: grok-adm, add to sudo group.

`sudo nano /etc/netplan/50-cloud-init.yaml`

<img width="592" height="235" alt="Screen Shot 2026-04-03 at 1 06 36 AM" src="https://github.com/user-attachments/assets/85f89ea3-91cb-4e80-b39d-732dc26320c9" />

`sudo netplan apply`

Set the system hostname:

`sudo hostnamectl set-hostname mgmt02`

`sudo nano /etc/hosts`

Update the file with your new hostname: (`Ubuntu >> mgmt02`)

`sudo nano /etc/cloud/cloud.cfg`

Update the file so preserve_hostname is set to true:

<img width="430" height="33" alt="Screen Shot 2026-02-08 at 7 25 19 PM" src="https://github.com/user-attachments/assets/eaad5e5f-ed70-4977-a3b3-dbf7c74fc478" />

sudo nano /etc/systemd/resolved.conf then add DNS and domain under [resolve]:

<img width="593" height="338" alt="Screen Shot 2026-04-03 at 1 11 18 AM" src="https://github.com/user-attachments/assets/953e89dc-b8c6-40c1-8b2c-6c4e2ff9b24e" />

`sudo systemctl restart systemd-resolved`

`sudo systemctl reboot`
~~~
sudo apt update
sudo apt install kea
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak
sudo nano /etc/kea/kea-dhcp4.conf
~~~
Replace contents with the following:
~~~
{
 "Dhcp4": {
   "interfaces-config": {
     "interfaces": [ "ens18" ]
   },

   "control-socket": {
     "socket-type": "unix",
     "socket-name": "/run/kea/kea4-ctrl-socket"
   },

   "lease-database": {
     "type": "memfile",
     "lfc-interval": 3600
   },

   "valid-lifetime": 3600,
   "renew-timer": 900,
   "rebind-timer": 1800,
   "authoritative": true,

   "subnet4": [
     {
       "id": 1,
       "subnet": "172.16.1.0/24",
       "pools": [
         {
           "pool": "172.16.1.100 - 172.16.1.150"
         }
       ],
       "option-data": [
         {
           "name": "routers",
           "data": "172.16.1.2"
         },
         {
           "name": "domain-name-servers",
           "data": "172.16.1.12"
         },
         {
           "name": "domain-name",
           "data": "grok.local"
         }
       ]
     }
   ],

   "loggers": [
     {
       "name": "kea-dhcp4",
       "output_options": [
         {
           "output": "/var/log/kea-dhcp4.log"
         }
       ],
       "severity": "INFO",
       "debuglevel": 0
     }
   ]
 }
}
~~~

`sudo systemctl enable --now isc-kea-dhcp4-server`

Verfiy:
~~~
sudo systemctl status isc-kea-dhcp4-server
sudo ss -ulpn | grep :67
~~~

Configure Windows clients
- Run in powershell on workstations:
~~~
ipconfig /release
ipconfig /renew
~~~
#
### Redundant DHCP Server (dhcp02)
### Final Config:
- OS: Ubuntu Server 24.04.02 Noble
- Hostname: dhcp02
- IP address: 172.16.1.11
- Network connectivity: Yes
- DNS resolving: Yes
- Local Admin: grok-adm

### Setup:
- Set up local admin account: grok-adm, add to sudo group.

`sudo nano /etc/netplan/50-cloud-init.yaml`

<img width="592" height="235" alt="Screen Shot 2026-04-03 at 1 06 36 AM" src="https://github.com/user-attachments/assets/85f89ea3-91cb-4e80-b39d-732dc26320c9" />

`sudo netplan apply`

Set the system hostname:

`sudo hostnamectl set-hostname mgmt02`

`sudo nano /etc/hosts`

Update the file with your new hostname: (`Ubuntu >> mgmt02`)

`sudo nano /etc/cloud/cloud.cfg`

Update the file so preserve_hostname is set to true:

<img width="430" height="33" alt="Screen Shot 2026-02-08 at 7 25 19 PM" src="https://github.com/user-attachments/assets/eaad5e5f-ed70-4977-a3b3-dbf7c74fc478" />

sudo nano /etc/systemd/resolved.conf then add DNS and domain under [resolve]:

<img width="593" height="338" alt="Screen Shot 2026-04-03 at 1 11 18 AM" src="https://github.com/user-attachments/assets/953e89dc-b8c6-40c1-8b2c-6c4e2ff9b24e" />

`sudo systemctl restart systemd-resolved`

`sudo systemctl reboot`

---
## Worksations (w01 + w02)
### w01 Final Config:
- OS: Windows 11
- Hostname: w01
- IP address: Configured Through DHCP
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
- Change hostname to w01 via settings.
- Control panel > System and Security > System > Domain or Workgroup > "Change..." > Member of Domain: "grok.local".
- Open Windows Defender Firewall, enable inbound icmpv4 traffic.
- Restart

#
### w02 Final Config:
- OS: Windows 11
- Hostname: w02
- IP address: Configured Through DHCP
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
- Change hostname to w02 via settings.
- Control panel > System and Security > System > Domain or Workgroup > "Change..." > Member of Domain: "grok.local".
- Open Windows Defender Firewall, enable inbound icmpv4 traffic.
- Restart

---
## File servers (dfs01 + dfs02)
### dfs01 Final Config:
- OS: Windows Server 2022 Core
- Hostname: dfs01
- IP address: 172.16.1.90
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
Open powershell and run sconfig, then set up the following configuration:
- Select option 2 for computer name, change computer name to dfs01, restart.
- After restart, open sconfig again and select option 5 for update setting > manual.
- Select option 8 for network settings > network adapter > set network adapter address > set a static ip address of 172.16.1.90 > network mask of 255.255.255.0 > 172.16.1.2 for default gateway.
- Select option 8 again > network adapter > preferred DNS server > 172.16.1.12
- Restart server, After restart, open sconfig.
- Select 1 for change domain > join grok.local domain > specify authorized user as grok\administrator

#
### dfs02 Final Config:
- OS: Windows Server 2022 Core
- Hostname: dfs02
- IP address: 172.16.1.91
- Network connectivity: Yes
- DNS resolving: Yes

### Setup:
Open powershell and run sconfig, then set up the following configuration:
- Select option 2 for computer name, change computer name to mgmt01, restart.
- After restart, open sconfig again and select option 5 for update setting > manual.
- Select option 8 for network settings > network adapter > set network adapter address > set a static ip address of 172.16.1.91 > network mask of 255.255.255.0 > 172.16.1.2 for default gateway.
- Select option 8 again > network adapter > preferred DNS server > 172.16.1.12
- Restart server, After restart, open sconfig.
- Select 1 for change domain > join grok.local domain > specify authorized user as grok\administrator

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
- Set up local admin account: deployer, add to sudo group.

`sudo nano /etc/netplan/50-cloud-init.yaml`

<img width="592" height="235" alt="Screen Shot 2026-04-03 at 1 06 36 AM" src="https://github.com/user-attachments/assets/85f89ea3-91cb-4e80-b39d-732dc26320c9" />

`sudo netplan apply`

Set the system hostname:

`sudo hostnamectl set-hostname mgmt02`

`sudo nano /etc/hosts`

Update the file with your new hostname: (`Ubuntu >> mgmt02`)

`sudo nano /etc/cloud/cloud.cfg`

Update the file so preserve_hostname is set to true:

<img width="430" height="33" alt="Screen Shot 2026-02-08 at 7 25 19 PM" src="https://github.com/user-attachments/assets/eaad5e5f-ed70-4977-a3b3-dbf7c74fc478" />

sudo nano /etc/systemd/resolved.conf then add DNS and domain under [resolve]:

<img width="593" height="338" alt="Screen Shot 2026-04-03 at 1 11 18 AM" src="https://github.com/user-attachments/assets/953e89dc-b8c6-40c1-8b2c-6c4e2ff9b24e" />

`sudo systemctl restart systemd-resolved`

`sudo systemctl reboot`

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
- Set up local admin account: deployer, add to sudo group.

`sudo nano /etc/netplan/50-cloud-init.yaml`

<img width="592" height="235" alt="Screen Shot 2026-04-03 at 1 06 36 AM" src="https://github.com/user-attachments/assets/85f89ea3-91cb-4e80-b39d-732dc26320c9" />

`sudo netplan apply`

Set the system hostname:

`sudo hostnamectl set-hostname mgmt02`

`sudo nano /etc/hosts`

Update the file with your new hostname: (`Ubuntu >> mgmt02`)

`sudo nano /etc/cloud/cloud.cfg`

Update the file so preserve_hostname is set to true:

<img width="430" height="33" alt="Screen Shot 2026-02-08 at 7 25 19 PM" src="https://github.com/user-attachments/assets/eaad5e5f-ed70-4977-a3b3-dbf7c74fc478" />

sudo nano /etc/systemd/resolved.conf then add DNS and domain under [resolve]:

<img width="593" height="338" alt="Screen Shot 2026-04-03 at 1 11 18 AM" src="https://github.com/user-attachments/assets/953e89dc-b8c6-40c1-8b2c-6c4e2ff9b24e" />

`sudo systemctl restart systemd-resolved`

`sudo systemctl reboot`
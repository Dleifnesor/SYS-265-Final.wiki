## Redundant DHCP Server (dhcp02)
### Final Config
- OS: Ubuntu Server 24.04.02 Noble
- Hostname: dhcp02
- IP address: 172.16.1.11
- Network connectivity: Yes
- DNS resolving: Yes
- Local Admin: deployer

### Setup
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

### Ansible
- Create the file /etc/sudoers.d/sys265
  - `sudo nano /etc/sudoers.d/sys265`
- Add the following line to that file:

<img width="626" height="71" alt="Screen Shot 2026-02-21 at 10 33 13 PM" src="https://github.com/user-attachments/assets/c64e7d3d-f9f8-4144-b060-7ff5bf5226e9" />

~~~
sudo chmod 440 /etc/sudoers.d/sys265
sudo visudo -c
~~~

---
## Redundant DHCP config

## Redundancy

* Once both dhcp servers have been installed, add this block above the initial subnet declaration for the primary server in the dhcp config file:

<img width="188" height="142" alt="image" src="https://github.com/user-attachments/assets/22bfcdd8-99c1-4c51-afc5-3069311006ea" />

* Make sure to include this pool inside the subnet declaration

<img width="208" height="68" alt="image" src="https://github.com/user-attachments/assets/36b12886-0c1f-44ad-9236-7fda54a352fc" />

* For the secondary backup dhcp server add this slightly different block above the subnet declaration, and don't forget to add the pool part in the subnet declaration too. This can be the same as the primary.

<img width="205" height="123" alt="image" src="https://github.com/user-attachments/assets/48a7cf49-3858-4ec7-994a-7e63f6fecd60" />

Start the primary, and then the secondary dhcp server. You should see mention of the redundancy relationship we called "dhcpredundancy"

<img width="734" height="85" alt="image" src="https://github.com/user-attachments/assets/59206735-10de-4a53-bea6-90f3d5dcf257" />
## DHCP Management Server / Ansible Controller (mgmt02)
### Final Config
- OS: Ubuntu Server 24.04.02 Noble
- Hostname: mgmt02
- IP address: 172.16.1.16
- Network connectivity: Yes
- DNS resolving: Yes
- Local Admin: deployer

### Setup
- Set up local admin account: deployer, add to sudo group.

`sudo nano /etc/netplan/50-cloud-init.yaml`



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

~~~
sudo -i
apt install ansible sshpass python3-paramiko
ssh-keygen
~~~
- Copy ID to all linux boxes:
~~~
ssh-copy-id -i /home/deployer/.ssh/id_XXXXXXX.pub deployer@HOSTNAME
~~~
~~~
eval $(ssh-agent)
ssh-add -t 288000
mkdir -p ansible/roles
cd ansible
sudo vi inventory.txt
~~~
<img width="390" height="558" alt="Screen Shot 2026-04-15 at 7 12 28 PM" src="https://github.com/user-attachments/assets/26f70612-0bef-4fe5-b999-9253f7432d33" />

- Then SSH into all boxes

~~~
ansible <WINDOWS MACHINES> -i inventory.txt -m ansible.windows.win_ping -k
ansible <LINUX MACHINES> -i inventory.txt -m ping
~~~

---
### Milestone 3 Ansible Requirements
## Wikimedia Server (docker01)
### Final Config
- OS: Ubuntu Server 24.04.02 Noble
- Hostname: docker01
- IP address: 172.16.1.5
- Network connectivity: Yes
- DNS resolving: Yes
- Local admin: deployer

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

---
## Docker Config

### Install Docker-Compose

`sudo apt-get install docker-compose`

Create a file called docker-compose.yml and write the following simple wikimedia setup.

<img width="344" height="373" alt="github" src="https://github.com/user-attachments/assets/d4cc805d-64ad-4b2f-ae33-324f58ccff57" />

Run `docker-compose up -d`

<img width="323" height="71" alt="github2" src="https://github.com/user-attachments/assets/51e3b400-d0d7-4d57-814c-10771f1c986b" />

Copy Docker system IP to a browser and connect using port 8080.

<img width="690" height="488" alt="image" src="https://github.com/user-attachments/assets/a4249697-eb84-4f05-a729-f7f1986bb44a" />

Set up the wiki by following the instructions on the page.

<img width="486" height="330" alt="image" src="https://github.com/user-attachments/assets/2c4666bc-f4db-4a7c-b55b-ff34e614711e" />

Optional: Download LocalSettings.php and uncomment the line in the yml to be able to apply them.


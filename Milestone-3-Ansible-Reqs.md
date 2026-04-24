## Milestone 3 Ansible Requirements

### Installing apt packages

We installed 'tree' and 'dnf' (updated version of yum) packages on each of our ubuntu boxes.

~~~
ansible ubuntu -i inventory.txt -m apt -a "name=tree state=present update_cache=yes" --become
ansible ubuntu -i inventory.txt -m apt -a "name=dnf state=present update_cache=yes" --become

ansible ubuntu -i inventory.txt -a "which tree"
ansible ubuntu -i inventory.txt -a "which dnf"
~~~

<img width="473" height="127" alt="Screen Shot 2026-04-22 at 2 13 09 AM" src="https://github.com/user-attachments/assets/b01907be-eebf-4b5c-9ac0-4b186e179898" />
<img width="467" height="128" alt="Screen Shot 2026-04-22 at 2 15 44 AM" src="https://github.com/user-attachments/assets/283255ac-843e-40c2-a863-eb5c41f6269b" />

### Adding Local Linux User

We used Ansible’s user module to create a new account (grok) on each of our ubuntu boxes. Since Linux doesn’t accept plaintext passwords, we generated a SHA-512 hash with OpenSSL and passed that to Ansible.

~~~
HASH=$(openssl passwd -6)
ansible ubuntu -i inventory.txt -m user -a "name=grok password='${HASH}' state=present" --become

ansible ubuntu -i inventory.txt -a "id grok"
ansible ubuntu -i inventory.txt -a "ls /home"
ansible ubuntu -i inventory.txt -a "sudo passwd -S grok"
~~~

<img width="460" height="308" alt="Screen Shot 2026-04-22 at 2 28 23 AM" src="https://github.com/user-attachments/assets/ea19e5c1-807c-4717-ba9a-ec5e86b47d44" />
<img width="531" height="127" alt="Screen Shot 2026-04-22 at 2 28 56 AM" src="https://github.com/user-attachments/assets/f09a8dd7-acb9-4dbd-ac01-4fa16ae542a0" />
<img width="453" height="127" alt="Screen Shot 2026-04-22 at 2 27 42 AM" src="https://github.com/user-attachments/assets/d045cc52-3b58-4e6e-9236-f1b553e8d319" />

### Adding Windows Domain User

~~~
ansible dc01 -i inventory.txt -m ansible.windows.win_shell -a 'New-ADUser -Name "grok" -SamAccountName "grok" -AccountPassword (ConvertTo-SecureString '<REDACTED>' -AsPlainText -Force) -Enabled $true' -k

ansible dc01 -i inventory.txt -m ansible.windows.win_shell -a 'Get-ADUser grok' -k
~~~

<img width="1033" height="276" alt="Screen Shot 2026-04-24 at 12 28 33 AM" src="https://github.com/user-attachments/assets/06c4dcc9-bd13-408c-b8a7-2cd66628288b" />

### Deploying Application Via Ansible Playbook

We used an ansible playbook to deploy Cockpit to util01, which is a web-based server management tool. After installation and enabling the service, we can access it from any machine on the network via port 9090 and manage the server through a browser.

~~~
cd ansible
sudo vi install_cockpit.yml

- name: Install and enable Cockpit on util01
  hosts: util01
  become: yes

  tasks:
    - name: Install cockpit package
      apt:
        name: cockpit
        state: present
        update_cache: yes

    - name: Enable cockpit service
      systemd:
        name: cockpit
        enabled: yes

    - name: Start cockpit service
      systemd:
        name: cockpit
        state: started
~~~
~~~
ansible-playbook -i inventory.txt install_cockpit.yml
ansible util01 -i inventory.txt -a "systemctl status cockpit"
~~~

<img width="758" height="400" alt="Screen Shot 2026-04-22 at 3 05 58 AM" src="https://github.com/user-attachments/assets/8c2a6b8b-7956-44ae-a132-e202fbe570c6" />

~~~
http://util01:9090
http://172.16.1.15:9090
~~~

<img width="812" height="571" alt="Screen Shot 2026-04-22 at 3 08 16 AM" src="https://github.com/user-attachments/assets/661b692d-ed81-4610-b9cd-019572c28444" />
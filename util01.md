## Utility Server (util01)
### Final Config
- OS: Ubuntu Server 24.04.02 Noble
- Hostname: util01
- IP address: 172.16.1.15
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

# Domain Join Utility — Ubuntu 24.04 to Active Directory

**Method:** `realmd` + `sssd`  
**Target Domain:** `grok.local`  
**OS:** Ubuntu 24.04 LTS

---

## Prerequisites
- UPDATE USING apt-get update / upgrade!! 
- DNS on the Ubuntu box must point to the AD domain controller
- Domain admin credentials available
- NTP synced within 5 minutes of the DC (Kerberos requirement)

---

## 1. Set DNS

Configure DNS to resolve `grok.local` via your DC. Edit the appropriate netplan config under `/etc/netplan/`, then verify:

```bash
nslookup grok.local
nslookup _ldap._tcp.grok.local
```

Both should return your DC. If either fails, stop and fix DNS before proceeding.

---

## 2. Install Packages

```bash
sudo apt update && sudo apt install -y \
  realmd \
  sssd \
  sssd-tools \
  libnss-sss \
  libpam-sss \
  adcli \
  samba-common-bin \
  oddjob \
  oddjob-mkhomedir \
  packagekit
```

---

## 3. Discover the Domain

```bash
sudo realm discover grok.local
```
<img width="536" height="227" alt="image" src="https://github.com/user-attachments/assets/980a5428-a344-4d56-bc6b-29f4face7b50" />

Expected output includes domain info and required packages. Failure here almost always means DNS is not resolving correctly.

---

## 4. Join the Domain

**Basic join:**

```bash
sudo realm join --user=Administrator grok.local
```

**Join to a specific OU:**

```bash
sudo realm join --user=Administrator \
  --computer-ou="OU=Computers,DC=grok,DC=local" \
  grok.local
```

Enter the domain admin password when prompted.

---

## 5. Configure SSSD

`realm join` generates `/etc/sssd/sssd.conf` automatically. Review and tune as needed:

```ini
[sssd]
domains = grok.local
config_file_version = 2
services = nss, pam

[domain/grok.local]
default_shell = /bin/bash
krb5_store_password_if_offline = True
cache_credentials = True
krb5_realm = GROK.LOCAL
realmd_tags = manages-system joined-with-adcli
id_provider = ad
fallback_homedir = /home/%u@%d
ad_domain = grok.local
use_fully_qualified_names = True
ldap_id_mapping = True
access_provider = ad
```

**Key options:**

| Option | Default | Notes |
|---|---|---|
| `use_fully_qualified_names` | `True` | Logins as `user@grok.local`; set `False` for shortname login |
| `fallback_homedir` | `/home/%u@%d` | Adjust path format as needed |
| `cache_credentials` | `True` | Allows login when DC is unreachable |

Restart SSSD after any changes:

```bash
sudo systemctl restart sssd
```

---

## 6. Enable Home Directory Auto-Creation

```bash
sudo pam-auth-update --enable mkhomedir
```

Or manually add to `/etc/pam.d/common-session`:

```
session optional pam_mkhomedir.so skel=/etc/skel umask=077
```

---

## 7. Verify

```bash
# Confirm domain membership
realm list

# Test AD user lookup
id Administrator@grok.local

# Test Kerberos authentication
kinit Administrator@GROK.LOCAL
klist
```
<img width="403" height="240" alt="image" src="https://github.com/user-attachments/assets/49618769-a97c-46da-ba10-d379cfc048b8" />

<img width="1126" height="77" alt="image" src="https://github.com/user-attachments/assets/47313191-6eb0-44fc-9a8d-8a846cedcb0c" />

<img width="587" height="85" alt="image" src="https://github.com/user-attachments/assets/a5d136e1-075c-46cf-9529-9eb61f4495ef" />

---

## 8. Restrict Login Access (Optional)

By default, all domain users can authenticate. To restrict:

```bash
# Allow only specific group
sudo realm permit --groups "Domain Admins"

# Allow specific user
sudo realm permit user@grok.local

# Deny all, then whitelist
sudo realm deny --all
sudo realm permit --groups "LinuxAdmins"
```

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| `realm discover` fails | DNS not pointing to DC | Set DNS to DC IP, verify `nslookup` |
| `realm join` fails with clock skew | NTP out of sync | `timedatectl` — sync to DC or same NTP source |
| Users not found after join | SSSD misconfigured | Check `systemctl status sssd`, review `/var/log/sssd/` |
| Login works but no home dir | PAM mkhomedir not enabled | Re-run `pam-auth-update --enable mkhomedir` |
| Intermittent auth failures | DC unreachable | Ensure `cache_credentials = True` in sssd.conf |

---

## Log Locations

```
/var/log/sssd/sssd.log          # Main SSSD daemon log
/var/log/sssd/sssd_grok.local.log  # Domain-specific log
/var/log/auth.log               # PAM authentication events
```

## AD Management Server (mgmt01)
### Final Config
- OS: Windows Server 2022 GUI
- Hostname: mgmt01
- IP address: 172.16.1.14
- Network connectivity: Yes
- DNS resolving: Yes

### Setup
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
### DNS
- Go to DNS > right click ad01 > DNS manager > new reverse lookup zone.
- Keep defaults, fill in 172.16.1 for network ID.
- Forward lookup zones > add host > create new A records and associated PTR records for all hosts:
<img width="544" height="379" alt="Screen Shot 2026-04-03 at 1 32 10 AM" src="https://github.com/user-attachments/assets/3b9fb5bc-8e53-4aa6-8546-cef66c9b684c" />

#
### Ansible
Run in admin powershell:
~~~
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
~~~
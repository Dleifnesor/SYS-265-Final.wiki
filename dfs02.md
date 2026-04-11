## File Server 2 (dfs02)
### Final Config
- OS: Windows Server 2022 Core
- Hostname: dfs02
- IP address: 172.16.1.91
- Network connectivity: Yes
- DNS resolving: Yes

### Setup
Open powershell and run sconfig, then set up the following configuration:
- Select option 2 for computer name, change computer name to mgmt01, restart.
- After restart, open sconfig again and select option 5 for update setting > manual.
- Select option 8 for network settings > network adapter > set network adapter address > set a static ip address of 172.16.1.91 > network mask of 255.255.255.0 > 172.16.1.2 for default gateway.
- Select option 8 again > network adapter > preferred DNS server > 172.16.1.12
- Restart server, After restart, open sconfig.
- Select 1 for change domain > join grok.local domain > specify authorized user as grok\administrator

### Ansible
Run in admin powershell:
~~~
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
~~~
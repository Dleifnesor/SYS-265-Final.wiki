
## Steps

### 1. Sysprep dc02

dc02 was cloned from dc01 and required a new machine SID before domain join would succeed.

```powershell
C:\Windows\System32\Sysprep\sysprep.exe /generalize /reboot /oobe
```

### 2. Rename

```powershell
Rename-Computer -NewName "dc02" -Restart
```

### 3. Static IP and DNS

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 172.16.1.13 -PrefixLength 24 -DefaultGateway 172.16.1.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.1.12
```

DNS must point to dc01 before promotion.

### 4. Install ADDS Role

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

### 5. Promote dc02

```powershell
Import-Module ADDSDeployment

$cred = New-Object System.Management.Automation.PSCredential(
    "grok-dmn-adm@grok.local",
    (ConvertTo-SecureString "YourActualPassword" -AsPlainText -Force)
)

Install-ADDSDomainController `
    -DomainName "grok.local" `
    -Credential $cred `
    -InstallDns:$true `
    -SiteName "Default-First-Site-Name" `
    -ReplicationSourceDC "dc01.grok.local" `
    -DatabasePath "C:\Windows\NTDS" `
    -LogPath "C:\Windows\NTDS" `
    -SysvolPath "C:\Windows\SYSVOL" `
    -SafeModeAdministratorPassword (ConvertTo-SecureString "YourDSRMPassword" -AsPlainText -Force) `
    -NoRebootOnCompletion:$false `
    -Force:$true
```

dc02 reboots automatically after promotion.

### 6. Set Global Catalog

```powershell
$dc = Get-ADDomainController -Identity dc02
Set-ADObject -Identity $dc.NTDSSettingsObjectDN -Replace @{options=1}
```

### 7. Update DNS on Both DCs

```powershell
# dc02
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.1.13, 172.16.1.12

# dc01
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.1.12, 172.16.1.13
```

### 8. Verify

```powershell
repadmin /replsummary
Get-ADDomainController -Filter * | Select-Object Name, IPv4Address, IsGlobalCatalog
dcdiag /test:replications
netdom query fsmo
```

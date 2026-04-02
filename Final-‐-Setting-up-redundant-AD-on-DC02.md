
## Objective

Add a redundant Active Directory Domain Services domain controller (dc02) to the existing grok.local domain hosted on dc01. Both machines are Windows Server Core. Management is performed from mgmt01, a Windows Server with GUI.

---

## Environment

| Host  | IP           | Role                        | OS                  |
|-------|--------------|-----------------------------|---------------------|
| dc01  | 172.16.1.12  | Primary DC, DNS, GC         | Windows Server Core |
| dc02  | 172.16.1.13  | Additional DC (target)      | Windows Server Core |
| mgmt01| 172.16.1.14  | Management workstation      | Windows Server (GUI)|

---

## Attempt 1 — Initial Promotion

### Steps Taken

Established remote session from mgmt01, imported `ADDSDeployment`, and ran `Install-ADDSDomainController` with the following parameters:

- `-DomainName grok.local`
- `-Credential (Get-Credential "grok\Administrator")`
- `-ReplicationSourceDC dc01.grok.local`
- `-InstallDns:$true`

### Error

```
Install-ADDSDomainController : Verification of user credential permissions failed.
An Active Directory domain controller for the domain "grok.local" could not be contacted.
Ensure that you supplied the correct DNS domain name.
FullyQualifiedErrorId : Test.VerifyUserCredentialPermissions.DCPromo.General.25
```

### Analysis

dc02 could not resolve or contact dc01 to validate credentials. Suspected DNS misconfiguration on dc02 pre-promotion.

### Remediation

Checked DNS client config and network connectivity:

```powershell
Get-DnsClientServerAddress -InterfaceAlias "Ethernet"
Test-NetConnection -ComputerName 172.16.1.12 -Port 389
```

LDAP port 389 test returned `TcpTestSucceeded : True` — network connectivity confirmed. DNS was set correctly to 172.16.1.12. Root cause was incorrect credential format (`grok\Administrator` instead of UPN) combined with the wrong account name.

---

## Attempt 2 — Correct Account + UPN Format

### Changes

- Identified that the domain admin account is `grok-dmn-adm`, not `Administrator`
- Switched credential format from `grok\Administrator` to `grok-dmn-adm@grok.local` (UPN) to force domain resolution via DNS

```powershell
$cred = New-Object System.Management.Automation.PSCredential(
    "grok-dmn-adm@grok.local",
    (ConvertTo-SecureString "YourActualPassword" -AsPlainText -Force)
)
```

### Error

```
Install-ADDSDomainController : Verification of user credential permissions failed.
The wizard cannot access the list of domains in the forest.
The user name or password is incorrect.
FullyQualifiedErrorId : Test.VerifyUserCredentialPermissions.DCPromo.General.26
```

### Analysis

Error changed from `General.25` to `General.26` — dc01 is now being reached and is attempting authentication, which confirms the UPN format worked. The password supplied to `ConvertTo-SecureString` was a placeholder and not the actual credential.

### Remediation

Validated credentials against dc01 directly using LDAP context:

```powershell
Add-Type -AssemblyName System.DirectoryServices.AccountManagement
$ctx = New-Object System.DirectoryServices.AccountManagement.PrincipalContext(
    [System.DirectoryServices.AccountManagement.ContextType]::Domain, "grok.local"
)
$ctx.ValidateCredentials("grok-dmn-adm", "YourActualPassword")
```

Note: `Test-ComputerSecureChannel` was also attempted but returned an error — this is expected behavior since dc02 is not yet domain-joined and has no secure channel to validate. It is not a useful diagnostic for pre-promotion workgroup machines.

---

## Attempt 3 — Correct Credentials

### Error

```
Install-ADDSDomainController : The operation failed because:
The attempt to join this computer to the "grok.local" domain failed.
"The domain join cannot be completed because the SID of the domain you attempted
to join was identical to the SID of this machine. This is a symptom of an
improperly cloned operating system install. You should run sysprep on this
machine in order to generate a new machine SID."
FullyQualifiedErrorId : DCPromo.General.54
```

### Analysis

dc02 was cloned from dc01 without running sysprep. Both machines shared an identical machine SID. Active Directory rejects domain joins where the joining machine's SID matches an existing domain member's SID.

### Remediation

Ran sysprep on dc02 to generate a new unique SID:

```powershell
C:\Windows\System32\Sysprep\sysprep.exe /generalize /reboot /oobe
```

- `/generalize` — strips machine SID, generates new one on next boot
- `/oobe` — triggers initial setup wizard on reboot
- `/reboot` — automatic reboot

After sysprep reboot, re-ran initial configuration (rename, static IP, DNS, role install) from scratch since sysprep removes installed roles.

---

## Final Successful Promotion

### Pre-promotion Configuration

```powershell
# Rename
Rename-Computer -NewName "dc02" -Restart

# Static IP and DNS (after rename reboot)
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 172.16.1.13 -PrefixLength 24 -DefaultGateway 172.16.1.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.1.12

# Install ADDS role
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

### Promotion Command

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

dc02 rebooted automatically after NTDS replication completed during promotion.

---

## Post-Promotion Verification

### Replication

```powershell
repadmin /replsummary
repadmin /syncall dc02 /AdeP
Get-ADDomainController -Filter * | Select-Object Name, IPv4Address, IsGlobalCatalog, Site
```

### Global Catalog

```powershell
$dc = Get-ADDomainController -Identity dc02
Set-ADObject -Identity $dc.NTDSSettingsObjectDN -Replace @{options=1}
Get-ADDomainController -Identity dc02 | Select-Object Name, IsGlobalCatalog
```

### DNS Client — Both DCs Updated

Each DC lists itself first, peer second:

```powershell
# dc02
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.1.13, 172.16.1.12

# dc01
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.1.12, 172.16.1.13
```

### Health Checks

```powershell
dcdiag /test:replications
dcdiag /test:netlogons
dcdiag /test:dns
Get-SmbShare | Where-Object {$_.Name -match "SYSVOL|NETLOGON"}
netdom query fsmo
```

---

## Outcome

dc02 successfully promoted as an additional domain controller and Global Catalog for grok.local. FSMO roles remain on dc01, which is appropriate for a two-DC environment. Both DCs are configured for mutual DNS redundancy.

---

## Issues Encountered — Summary

| Attempt | Error Code          | Root Cause                                      | Fix                                              |
|---------|---------------------|-------------------------------------------------|--------------------------------------------------|
| 1       | DCPromo.General.25  | Wrong account name, ambiguous credential format | Use UPN format, correct account `grok-dmn-adm`  |
| 2       | DCPromo.General.26  | Placeholder password in ConvertTo-SecureString  | Supply actual credential password                |
| 3       | DCPromo.General.54  | dc02 cloned from dc01, duplicate machine SID    | Run sysprep /generalize on dc02 before promoting |

---

## Notes

- `Test-ComputerSecureChannel` is not a valid pre-promotion diagnostic for workgroup machines — it requires an existing domain trust to function
- DNS on dc02 must point to an existing DC before `Install-ADDSDomainController` will validate credentials
- Cloned VMs must always be sysprepped before domain joining or DC promotion to avoid SID conflicts
- FSMO roles do not need to be transferred in a two-DC setup unless dc01 is permanently decommissioned


## What the GPO Configures

**Computer Configuration registry values:**

| Key | Value | Purpose |
|---|---|---|
| `HKLM\System\CurrentControlSet\Control\Terminal Server\fDenyTSConnections` | `0` | Enables RDP |
| `HKLM\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp\UserAuthentication` | `0` | Disables NLA requirement |

**Firewall rule:**

Allows inbound TCP on port 3389 via GPO registry-based firewall policy.

**Restricted Groups:**

Adds `Domain Users` (SID `S-1-5-32-555`) to the local `Remote Desktop Users` group on target machines, allowing all domain users to initiate RDP sessions.

---

## Prerequisites

- W1 and W2 must be in `OU=Workstations,DC=grok,DC=local`
- GPO must be linked and enabled on the Workstations OU
- `gpupdate /force` must be run on both machines after GPO creation
- Machines should be rebooted after initial GPO application for Restricted Groups to take effect

---

## Deployment Steps

### 1. Create Workstations OU and move computers (dc01)

```powershell
New-ADOrganizationalUnit -Name "Workstations" -Path "DC=grok,DC=local"
Move-ADObject -Identity (Get-ADComputer "w01").DistinguishedName -TargetPath "OU=Workstations,DC=grok,DC=local"
Move-ADObject -Identity (Get-ADComputer "w02").DistinguishedName -TargetPath "OU=Workstations,DC=grok,DC=local"
```

### 2. Create and configure GPO (dc01)

```powershell
New-GPO -Name "Workstations-RDP-Policy" -Domain "grok.local"

Set-GPRegistryValue -Name "Workstations-RDP-Policy" `
    -Key "HKLM\System\CurrentControlSet\Control\Terminal Server" `
    -ValueName "fDenyTSConnections" -Type DWord -Value 0

Set-GPRegistryValue -Name "Workstations-RDP-Policy" `
    -Key "HKLM\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" `
    -ValueName "UserAuthentication" -Type DWord -Value 0

New-GPLink -Name "Workstations-RDP-Policy" -Target "OU=Workstations,DC=grok,DC=local" -LinkEnabled Yes
```

### 3. Apply on W1 and W2

```powershell
gpupdate /force
Restart-Computer -Force
```

---

## Test Procedure

**From W1:**
```powershell
mstsc /v:w02
```
Log in as a domain user. RDP session should connect to W2.

**From W2:**
```powershell
mstsc /v:w01
```
Log in as a domain user. RDP session should connect to W1.

**Verify GPO is applied:**
```powershell
gpresult /r | Select-String "Workstations-RDP-Policy"
```

**Verify RDP is enabled:**
```powershell
Get-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name "fDenyTSConnections"
# Should return 0
```

---

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| RDP connection refused | fDenyTSConnections still 1 | `gpupdate /force` then reboot |
| Credentials don't work | User not in Remote Desktop Users | Check Restricted Groups in GPO |
| NLA blocking login | UserAuthentication set to 1 | Set to 0 in GPO |
| GPO not applied | Computer not in Workstations OU | `Get-ADComputer w01 \| Select DistinguishedName` |
| Same user conflict | User logged in on console | Log off console session first or use different user |

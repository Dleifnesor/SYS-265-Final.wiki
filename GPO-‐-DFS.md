
GPO Name: `Workstations-DFS-Profiles`  
Linked To: `OU=Workstations,DC=grok,DC=local` and `DC=grok,DC=local` (domain root)  
Applies To: W1 (172.16.1.104), W2 (172.16.1.101)  
DFS Namespace: `\\grok.local\profiles`  
DFS Folder: `\\grok.local\profiles\data`

| Folder | Setting | Root Path |
|---|---|---|
| Desktop | Basic - Redirect everyone's folder | `\\grok.local\profiles\data` |
| Documents | Basic - Redirect everyone's folder | `\\grok.local\profiles\data` |

**AD User Objects:**

Each user's profile path, home drive, and home directory are set:

| Attribute | Value |
|---|---|
| Profile Path | `\\grok.local\profiles\data\<username>` |
| Home Drive | `H:` |
| Home Directory | `\\grok.local\profiles\data\<username>\Documents` |

---

Deployment 

1. Set up DFS shares on dfs01 and dfs02

Run on both dfs01 and dfs02:

```powershell
Install-WindowsFeature -Name FS-DFS-Namespace, FS-DFS-Replication, RSAT-DFS-Mgmt-Con -IncludeManagementTools
New-Item -Path "C:\Shares\Profiles" -ItemType Directory -Force
New-SmbShare -Name "Profiles" -Path "C:\Shares\Profiles" -FullAccess "grok\Domain Admins" -ChangeAccess "grok\Domain Users"
icacls "C:\Shares\Profiles" /inheritance:r
icacls "C:\Shares\Profiles" /grant "BUILTIN\Administrators:(OI)(CI)F"
icacls "C:\Shares\Profiles" /grant "grok\Domain Admins:(OI)(CI)F"
icacls "C:\Shares\Profiles" /grant "grok\Domain Users:(OI)(CI)M"
icacls "C:\Shares\Profiles" /grant "CREATOR OWNER:(OI)(CI)F"
```

2. Create DFS namespace on dc01

```powershell
Install-WindowsFeature -Name FS-DFS-Namespace -IncludeManagementTools
New-Item -Path "C:\DFSRoots\profiles" -ItemType Directory -Force
New-SmbShare -Name "profiles" -Path "C:\DFSRoots\profiles" -FullAccess "Everyone"
New-DfsnRoot -Path "\\grok.local\profiles" -TargetPath "\\dc01\profiles" -Type DomainV2
New-DfsnFolder -Path "\\grok.local\profiles\data" -TargetPath "\\dfs01\Profiles"
New-DfsnFolderTarget -Path "\\grok.local\profiles\data" -TargetPath "\\dfs02\Profiles"
```

3. Create and configure GPO on dc01

```powershell
New-GPO -Name "Workstations-DFS-Profiles" -Domain "grok.local"

Set-GPRegistryValue -Name "Workstations-DFS-Profiles" `
    -Key "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\CurrentVersion\winlogon" `
    -ValueName "RoamingUserProfilePath" -Type ExpandString `
    -Value "\\grok.local\profiles\data\%USERNAME%"

Set-GPRegistryValue -Name "Workstations-DFS-Profiles" `
    -Key "HKLM\SOFTWARE\Policies\Microsoft\Windows\System" `
    -ValueName "DeleteRoamingCachedProfiles" -Type DWord -Value 1

New-GPLink -Name "Workstations-DFS-Profiles" -Target "OU=Workstations,DC=grok,DC=local" -LinkEnabled Yes
New-GPLink -Name "Workstations-DFS-Profiles" -Target "DC=grok,DC=local" -LinkEnabled Yes

Set-GPPermission -Name "Workstations-DFS-Profiles" -TargetName "Authenticated Users" -TargetType Group -PermissionLevel GpoApply
```

4. Configure folder redirection via GPMC GUI on mgmt01

```
gpmc.msc > Workstations-DFS-Profiles > Edit
User Configuration > Policies > Windows Settings > Folder Redirection
  Right-click Desktop > Properties
    Setting: Basic - Redirect everyone's folder to the same location
    Target: Create a folder for each user under the root path
    Root Path: \\grok.local\profiles\data
  Repeat for Documents
```

5. Update AD user objects on dc01

```powershell
Get-ADUser -Filter * -SearchBase "CN=Users,DC=grok,DC=local" | ForEach-Object {
    Set-ADUser $_ `
        -ProfilePath "\\grok.local\profiles\data\$($_.SamAccountName)" `
        -HomeDrive "H:" `
        -HomeDirectory "\\grok.local\profiles\data\$($_.SamAccountName)\Documents"
}
```

6. Apply on W1 and W2

```powershell
gpupdate /force
```

Log off and back on as a domain user.

---

Test Procedure

Test 1: Verify DFS namespace is functional

```powershell
Test-Path "\\grok.local\profiles\data"
dir "\\grok.local\profiles\data"
```

Test 2: Verify DFS redundancy

On dc01:
```powershell
Get-DfsnFolderTarget -Path "\\grok.local\profiles\data" | Select-Object TargetPath, State
```
Both targets should show `Online`. Shut down dfs01 in Proxmox, then:
```powershell
Test-Path "\\grok.local\profiles\data"
```
Should still return `True` (served by dfs02).

Test 3: Verify folder redirection

On W1:
```powershell
(Get-ItemProperty "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders").Desktop
(Get-ItemProperty "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders").Personal
```
Both should point to `\\grok.local\profiles\data\<username>\...`

Test 4
On W1:
```powershell
New-Item "$env:USERPROFILE\Desktop\DFS-PROOF.txt" -Value "created on W1"
dir "\\grok.local\profiles\data\Administrator\Desktop"
```

On W2:
```powershell
dir "\\grok.local\profiles\data\Administrator\Desktop"
```
`DFS-PROOF.txt` should appear on both.

---

Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| "Can't sign in to your account" | Local cached profile conflicts with roaming | Delete local profile via `sysdm.cpl > User Profiles` as a different user |
| Desktop files not on DFS | Folder redirection not applied | Check GPMC GUI folder redirection settings, ensure GPO linked to domain root |
| DFS namespace not found | DFS Namespace role not installed on dc01 | `Install-WindowsFeature FS-DFS-Namespace` |
| Profile path empty in AD | `Set-ADUser` not run | Re-run Step 5 above |
| GPO not applying to user | GPO only linked to Workstations OU | Link to domain root for User Config settings |

---

## Key Files and Paths

| Item | Path |
|---|---|
| DFS namespace root | `\\grok.local\profiles` |
| DFS folder | `\\grok.local\profiles\data` |
| dfs01 share | `\\dfs01\Profiles` -> `C:\Shares\Profiles` |
| dfs02 share | `\\dfs02\Profiles` -> `C:\Shares\Profiles` |
| dc01 namespace root | `\\dc01\profiles` -> `C:\DFSRoots\profiles` |
| User profile on DFS | `\\grok.local\profiles\data\<username>` |

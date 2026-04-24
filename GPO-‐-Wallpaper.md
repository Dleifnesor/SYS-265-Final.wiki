
Domain Group Policy that enforces a corporate wallpaper on W1, W2, and MGMT1. Users cannot change the wallpaper while the policy is active.

**GPO Name:** `Corporate-Wallpaper-Policy`  
**Linked To:** `DC=grok,DC=local` (domain root)  
**Applies To:** W1 (172.16.1.104), W2 (172.16.1.101), MGMT1 (172.16.1.14)  
**Wallpaper Location:** `\\dc01\NETLOGON\wallpaper.jpg`

---

---

Deployment

 1. Place wallpaper in NETLOGON share

From mgmt01:
```powershell
Copy-Item "C:\Wallpaper\lckscr.jpg" "\\dc01\NETLOGON\wallpaper.jpg"
Test-Path "\\dc01\NETLOGON\wallpaper.jpg"
```

 2. Create and configure GPO on dc01

```powershell
Import-Module GroupPolicy

New-GPO -Name "Corporate-Wallpaper-Policy" -Domain "grok.local"

Set-GPRegistryValue -Name "Corporate-Wallpaper-Policy" `
    -Key "HKCU\Control Panel\Desktop" `
    -ValueName "Wallpaper" -Type ExpandString `
    -Value "\\dc01\NETLOGON\wallpaper.jpg"

Set-GPRegistryValue -Name "Corporate-Wallpaper-Policy" `
    -Key "HKCU\Control Panel\Desktop" `
    -ValueName "WallpaperStyle" -Type String -Value "10"

Set-GPRegistryValue -Name "Corporate-Wallpaper-Policy" `
    -Key "HKCU\Control Panel\Desktop" `
    -ValueName "TileWallpaper" -Type String -Value "0"

Set-GPRegistryValue -Name "Corporate-Wallpaper-Policy" `
    -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\ActiveDesktop" `
    -ValueName "NoChangingWallPaper" -Type DWord -Value 1
```

3. Link GPO to domain root

```powershell
New-GPLink -Name "Corporate-Wallpaper-Policy" -Target "DC=grok,DC=local" -LinkEnabled Yes
```

4. Ensure Apply permission exists

```powershell
Set-GPPermission -Name "Corporate-Wallpaper-Policy" -TargetName "Authenticated Users" -TargetType Group -PermissionLevel GpoApply
```

 5. Apply on W1, W2, and MGMT1

```powershell
gpupdate /force
```

Log off and back on as a domain user. Wallpaper applies at user logon.

---

## Important Notes

- The wallpaper GPO is a **User Configuration** policy. It applies based on where the **user object** lives in AD, not where the computer is. This is why it must be linked to the domain root, not just the Workstations OU.
- The NETLOGON share (`\\dc01\NETLOGON\`) is automatically available on all domain controllers and accessible to all domain members without extra configuration.
- If the wallpaper appears as solid black, the image file is not reachable from the client at logon time. Verify with `Test-Path "\\dc01\NETLOGON\wallpaper.jpg"` from the affected machine.

---

Test Procedure

### Test 1: Verify GPO is applied

On W1, W2, and MGMT1:
```powershell
gpresult /r | Select-String "Corporate-Wallpaper-Policy"
```
Should appear under Applied Group Policy Objects.

Test 2: Verify wallpaper registry value

```powershell
(Get-ItemProperty "HKCU:\Control Panel\Desktop" -Name Wallpaper).Wallpaper
```
Should return `\\dc01\NETLOGON\wallpaper.jpg`.


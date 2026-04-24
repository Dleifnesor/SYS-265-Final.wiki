## RDP Policy

```powershell
Import-Module GroupPolicy

New-GPO -Name "Workstations-RDP-Policy" -Domain "grok.local"

Set-GPRegistryValue -Name "Workstations-RDP-Policy" `
    -Key "HKLM\System\CurrentControlSet\Control\Terminal Server" `
    -ValueName "fDenyTSConnections" -Type DWord -Value 0

Set-GPRegistryValue -Name "Workstations-RDP-Policy" `
    -Key "HKLM\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" `
    -ValueName "UserAuthentication" -Type DWord -Value 1

New-GPLink -Name "Workstations-RDP-Policy" -Target "OU=Workstations,DC=grok,DC=local" -LinkEnabled Yes
```

## Wallpaper GPO

```powershell
New-GPO -Name "Corporate-Wallpaper-Policy" -Domain "grok.local"

Set-GPRegistryValue -Name "Corporate-Wallpaper-Policy" `
    -Key "HKCU\Control Panel\Desktop" `
    -ValueName "Wallpaper" -Type ExpandString `
    -Value "\\dc01\NETLOGON\wallpaper.jpg"

Set-GPRegistryValue -Name "Corporate-Wallpaper-Policy" `
    -Key "HKCU\Control Panel\Desktop" `
    -ValueName "WallpaperStyle" -Type String -Value "10"

Set-GPRegistryValue -Name "Corporate-Wallpaper-Policy" `
    -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\ActiveDesktop" `
    -ValueName "NoChangingWallPaper" -Type DWord -Value 1

New-GPLink -Name "Corporate-Wallpaper-Policy" -Target "OU=Workstations,DC=grok,DC=local" -LinkEnabled Yes
New-GPLink -Name "Corporate-Wallpaper-Policy" -Target "OU=Management,DC=grok,DC=local" -LinkEnabled Yes

```
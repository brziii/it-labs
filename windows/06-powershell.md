# PowerShell administration

## What I worked through

| Topic | Examples |
| --- | --- |
| Help system | `Get-Help Get-Service -Examples`, `-Detailed`, `-Full`, `-ShowWindow`, `Update-Help`, wildcards like `Get-Help *service*` |
| Discovering commands | `Get-Command -Noun Service`, `Get-Command -Module ActiveDirectory` |
| Objects and the pipeline | `Get-Member`, `Select-Object`, `Where-Object`, `Sort-Object`, `Format-Table` |
| Modules | `Get-Module -ListAvailable`, `Import-Module`, `Install-Module` |
| Admin objects | AD users and groups, local accounts, event logs, processes |
| Services | `Get-Service`, `Start-/Stop-/Restart-Service`, `Set-Service -StartupType` |
| Profiles | `$PROFILE`, adding aliases and functions that load at startup |
| Remoting | `Enable-PSRemoting`, `Enter-PSSession`, `Invoke-Command` across several machines |
| PowerShell Web Access | Installed the gateway and authorization rules to run PowerShell from a browser |
| WinRM | `winrm quickconfig`, TrustedHosts for machines outside the domain |
| Execution policy | `Get-ExecutionPolicy -List`, scopes, `RemoteSigned` vs `AllSigned` |

## Examples

```powershell
# Stopped services that are set to start automatically
Get-Service | Where-Object { $_.Status -eq 'Stopped' -and $_.StartType -eq 'Automatic' }

# Top 5 processes by memory
Get-Process | Sort-Object WorkingSet -Descending | Select-Object -First 5 Name, Id, @{n='MB';e={[int]($_.WorkingSet/1MB)}}

# Create users from a CSV
Import-Csv .\users.csv | ForEach-Object {
    New-ADUser -Name $_.Name -SamAccountName $_.Sam -Path "OU=Staff,DC=corp,DC=example,DC=lab" `
        -AccountPassword (Read-Host -AsSecureString "Temp password") -Enabled $true
}

# Run a command on several servers at once
Invoke-Command -ComputerName SRV01, SRV02 -ScriptBlock { Get-Service W32Time }
```

## Notes

- `Get-Help`, `help` and `man` all show the same content. `help` and `man` just page the output.
- Execution policy is a safety guard, not a security boundary. It stops scripts from running by accident, not a determined user.

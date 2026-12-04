# Hyper-V troubleshooting: a VM stuck in "Stopping"

## Scenario

A VM hangs in the **Stopping** state. Turn Off and Reset don't respond, and Task Manager can't end it.

## How Hyper-V runs VMs

- **vmms.exe** (Virtual Machine Management Service) manages VMs on the host.
- For each running VM, VMMS starts a **vmwp.exe** (VM worker process). That process belongs to the VM and is named after the VM's GUID.

## Fix

```powershell
# 1. Get the VM's GUID
Get-VM -Name "PC01" | Select-Object Name, Id, State

# 2. Find the worker process for that GUID
Get-CimInstance Win32_Process -Filter "Name='vmwp.exe'" |
    Where-Object CommandLine -match "<vm-guid>" |
    Select-Object ProcessId, CommandLine

# 3. Kill only that VM's worker process
Stop-Process -Id <pid> -Force
```

The VM goes to Off, and the other VMs aren't affected.

## Notes

- Restarting **vmms.exe** does **not** shut down running VMs, because each one runs in its own worker process. You only lose the ability to manage them until the service comes back.
- Killing a worker process is like pulling the power on that VM. Use it as a last resort, after a normal shutdown has failed.

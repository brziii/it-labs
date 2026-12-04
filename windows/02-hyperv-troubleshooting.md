# Hyper-V troubleshooting: a VM stuck in "Stopping"

## Scenario

A VM hangs in the **Stopping** state. Turn Off and Reset don't respond, and Task Manager can't end it.

## How Hyper-V runs VMs

- **vmms.exe** (Virtual Machine Management Service) manages VMs on the host.
- For each running VM, VMMS starts a **vmwp.exe** (VM worker process). That process belongs to the VM and is named after the VM's GUID.

## How I worked through it

1. Confirmed the symptom: **Hyper-V Manager** showed the VM as **Stopping**, and **Turn Off** and **Reset** did nothing.
2. Ruled out a host reboot, because other production VMs were running on it.
3. Listed every VM with its GUID (`Get-VM | Select Name, Id, State`). The GUID is also the name of the VM's config files under the Virtual Machines folder.
4. Matched each GUID to a `vmwp.exe` PID. In **Task Manager → Details** you can add the *Command line* column, or use PowerShell (below).
5. Tried **End task** on that `vmwp.exe` in Task Manager. It was refused ("Access is denied"), because the worker process runs under the VM's virtual account.
6. Killed it from an **elevated** PowerShell with `Stop-Process -Force`, which worked.
7. Checked Hyper-V Manager: the VM was **Off** and the other VMs were still running. Started it again normally.

## Commands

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

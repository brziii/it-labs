# OS deployment with WDS and MDT

## Goal

PXE-boot bare-metal VMs and install Windows Server 2025 or Windows 11 automatically, with an application included, from a deployment server.

## What I built

1. On the DC: added the **WDS** role, confirmed **DHCP** was serving the internal network, and disabled NetBIOS over TCP/IP on the internal NIC.
2. Installed the **Windows ADK** (Deployment Tools and USMT only), the **Windows PE add-on**, and the **Microsoft Deployment Toolkit (MDT)**.
3. In Deployment Workbench: created a **deployment share** and imported the full source files for Windows Server 2025 and Windows 11.
4. Created **task sequences**: Standard Server for Server 2025 Datacenter (Desktop Experience) and Standard Client for Windows 11 Pro.
5. Imported an application (Notepad++) with a silent install command and added it to the task sequence.
6. Edited the share's rules (`CustomSettings.ini` / `Bootstrap.ini`) to skip wizard pages.
7. **Updated the deployment share** to build LiteTouch boot images, and added the x64 boot WIM to WDS.
8. PXE-booted a blank Generation 2 VM, picked a task sequence, and watched it install end to end.

## Example rules

```ini
[Settings]
Priority=Default

[Default]
OSInstall=Y
SkipCapture=YES
SkipAdminPassword=YES
SkipProductKey=YES
SkipBDDWelcome=YES
SkipTimeZone=YES
TimeZoneName=Pacific Standard Time
```

## Notes

- If PXE boot times out, check that DHCP and WDS can see each other, the VM is set to network boot, and Secure Boot works with the boot image.
- After any change to the deployment share, you have to **Update Deployment Share** and replace the boot image in WDS.

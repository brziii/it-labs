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

## Going further: reference image capture

1. Created a **DeployUser** service account with Read on the deployment share (Modify on the `Captures` folder only), and put its credentials in `Bootstrap.ini` so PXE clients don't ask for them.
2. Set `SkipCapture=NO`, built a reference VM from the Server 2025 task sequence with the app installed, and chose **Capture an image of this reference computer**. MDT runs Sysprep, reboots into WinPE and captures a `.wim`.
3. Imported the captured `.wim` as a **custom image**, built a new task sequence from it, and deployed a fresh VM that already had the app.
4. Turned on **deployment monitoring** to watch each install from the Workbench, and aimed for a summary with 0 errors and 0 warnings.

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

- On the WDS server, turning off **TFTP Variable Window Extension** fixed boot-image downloads that stalled.
- Windows Server 2025 has no 32-bit WinPE, so the x86 platform has to be unticked in the deployment share properties.
- If a capture fails, check the permissions on the `Captures` folder first.

- If PXE boot times out, check that DHCP and WDS can see each other, the VM is set to network boot, and Secure Boot works with the boot image.
- After any change to the deployment share, you have to **Update Deployment Share** and replace the boot image in WDS.

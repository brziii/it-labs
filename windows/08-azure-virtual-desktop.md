# Azure Virtual Desktop

## What I built

**Deployment**
1. Prepared the subscription: registered the `Microsoft.DesktopVirtualization` resource provider and created a resource group and virtual network.
2. Deployed a **host pool** with session host VMs.
3. Created an **application group** (desktop and RemoteApp).
4. Created a **workspace** and registered the application group to it.
5. Gave a user group access through the application group.

**Management**
- Reviewed the host pool properties (load balancing: breadth-first vs depth-first, max sessions).
- Assigned the RBAC role the AVD service principal needs (for example for autoscale).
- Set a **scheduled agent update** window.
- Changed **RDP properties**: drive and clipboard redirection, multi-monitor, audio.

**Client access**
- Installed the Windows App / Remote Desktop client on Windows 11, subscribed to the workspace, and launched both the full desktop and a RemoteApp.

## Notes

- Breadth-first spreads users across hosts for better performance. Depth-first fills one host before using the next, so fewer hosts need to run and it costs less.
- Users need two things: a role on the **application group**, and a sign-in with Entra ID. Having access to the host pool is not enough.

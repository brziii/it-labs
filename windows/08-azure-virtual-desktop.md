# Azure Virtual Desktop

Deployed AVD end to end in the Azure portal: a pooled host pool of **Microsoft Entra-joined** Windows 11 multi-session hosts, a full desktop for one group and RemoteApps for another, then tuned the host pool and connected as each user.

## 1. Prepare the subscription

1. **Cloud Shell (PowerShell)**: registered the AVD resource provider:
   ```powershell
   Register-AzResourceProvider -ProviderNamespace Microsoft.DesktopVirtualization
   ```
2. **Microsoft Entra ID**: created two test users and two security groups:

   | Group | Member | Gets |
   | --- | --- | --- |
   | `AVD-DAG` | User1 | Full desktop |
   | `AVD-RemoteApp` | User2 | Individual apps |

3. **Virtual network** `avd-vnet` (`10.20.0.0/16`) in its own resource group, with subnet `hp1-Subnet` (`10.20.1.0/24`). I turned **off** "Enable private subnet (no default outbound access)", because the session hosts need outbound internet to register with the AVD service.

I picked a region with spare capacity. The first region I tried had no D-series quota available.

## 2. Host pool and session hosts

**Azure Virtual Desktop → Host pools → Create**:

| Tab | Setting | Value |
| --- | --- | --- |
| Basics | Host pool type | **Pooled** |
| | Load balancing | Breadth-first |
| | Preferred app group type | Desktop |
| Virtual machines | Name prefix / count | `sh` × **2** |
| | Image | Windows 11 Enterprise **multi-session** + Microsoft 365 Apps, Gen2 |
| | Size / disk | Standard D2s_v3, Standard HDD |
| | Network | `avd-vnet` / `hp1-Subnet`, basic NSG, **no public inbound ports** |
| | Join | **Microsoft Entra ID** (no on-prem AD needed) |
| Workspace | Register desktop app group | No (done later) |

Deployment took about 20 minutes. One host stuck in **Upgrading** health, and restarting the VM fixed it.

## 3. Application groups

1. **Desktop**: the auto-created `hp1-DAG` → **Assignments → Add** → `AVD-DAG`.
2. **RemoteApp `Office`**: **Application groups → Create**, type **RemoteApp**, then **Add applications** from **Start menu**: Word, Excel, PowerPoint. Assigned to `AVD-RemoteApp`.
3. **RemoteApp `Utilities`**: added an app by **file path**: `C:\Windows\System32\cmd.exe`, icon from the same file, index 0. Assigned to `AVD-RemoteApp`.

## 4. Workspace

**Workspaces → Create** `avd-ws1`, then **Application groups → Add** all three groups. Users only see app groups registered to a workspace they subscribe to.

## 5. Access for Entra-joined hosts

Assigning a user to an app group lets them *see* the resource. With Entra-joined hosts they also need an RBAC role to *sign in to the VM*. On the session host resource group → **Access control (IAM) → Add role assignment**:
- **Virtual Machine User Login** → both AVD groups.
- **Virtual Machine Administrator Login** → the admin group.

## 6. Manage the host pool

**Properties**:
- **Start VM on connect: Yes**, so hosts can stay deallocated until someone connects. This needs an extra role for the AVD service itself:
  ```powershell
  $subId = (Get-AzSubscription).Id
  New-AzRoleAssignment -RoleDefinitionName "Desktop Virtualization Power On Contributor" `
      -ApplicationId "9cdead84-a844-4324-93f2-b2e6bb768d07" -Scope "/subscriptions/$subId"
  ```
  (That application ID is Azure Virtual Desktop's own service principal, and it's the same in every tenant.)
- **Load balancing: Depth-first**, **max sessions 8**: fill one host before using the next, so the other can stay off.

**Scheduled agent updates**: on, using the host's local time zone, **Saturday 11 PM**.

**RDP Properties**:
- **Connection information**: Microsoft Entra single sign-on on.
- **Session behavior**: client automatically tries to reconnect.
- Reviewed **Device redirection** (drives, clipboard, audio/video) and **Display settings** (multi-monitor, smart sizing).
- **Advanced**: my lab PC isn't Entra-joined, so the connection failed until I added `;targetisaadjoined:i:1` and removed `enablerdsaadauth:i:...`.

## 7. Connect as each user

1. Installed the **Remote Desktop client (MSI)** on Windows 11. The Store app can't connect to Entra-joined hosts.
2. **Subscribe** as **User1**: only **SessionDesktop** appeared. Set it to use selected displays, connected, and got a full Windows 11 desktop. Signed out.
3. **Unsubscribe**, then subscribe as **User2**: four icons, **Command Prompt, Word, Excel, PowerPoint**, and no desktop.
4. Opened Command Prompt: it ran as a window on my PC, and `hostname` returned `sh-0` / `sh-1`, proving it was running on a session host. Then `logoff`, and opened the Office apps the same way.
5. **Deleted the resource groups** afterwards, because running session hosts bill by the hour.

## Notes

- **Breadth-first** spreads users across hosts for performance. **Depth-first** packs them onto as few hosts as possible to save cost, which pairs well with Start VM on connect.
- A user needs **three** things: membership in a group assigned to an **application group**, that app group registered to a **workspace**, and (for Entra-joined hosts) the **VM User Login** role.
- Signing in to the client with one Entra account and to Windows with another isn't supported. It fails or loops.

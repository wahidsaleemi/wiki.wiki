# Windows Virtual Desktop and VDI

## List of lists

[Bart Roels GitHub](https://github.com/BartRoels/WVD/) - List of WVD learning resources and on-demand sessions.

## WVD Getting Started

- [WVD Adoption Scenario](https://docs.microsoft.com/azure/cloud-adoption-framework/scenarios/wvd/) - Considerations and recommendations for WVD which are aligned to Enterprise-scale landing zones (from the Cloud Adoption Framework)
- [WVD Solution Factory](https://github.com/Azure/WVD_CAF_SolutionFactory) - List of tasks to enable WVD which is aligned to the Cloud Adoption Framework.
- [FastTrack for Azure WVD Delivery](https://github.com/Azure/fta-deliveryhowto/blob/master/articles/WVD/wvd.md) - For companies who have Microsoft's FastTrack for Azure benefit.

## WVD Enablement Learning Resources

<details>
<summary>Click to expand</summary>
The following table contains links to learning resources.

| Content                                                      | Description                            |
| ------------------------------------------------------------ | :------------------------------------- |
| [Windows Virtual Desktop What's New](https://aka.ms/wvdwhatsnew) | WVD What's New                         |
| [Windows Virtual Desktop Learning Path - Public](https://docs.microsoft.com/learn/paths/m365-wvd/) | WVD Learning Path                      |
| [Windows Virtual Desktop (Microsoft Cloud Workshop)](https://github.com/dwnatwick/MCW-Windows-Virtual-Desktop) | Microsoft Cloud Workshop hands-on labs |
| [Azure Academy (WVD Playlist)](https://aka.ms/AzureAcademy-WVD) | Azure Academy WVD Playlist             |
</details>
## WVD Management

The following table shows partner solutions that can help manage WVD deployments. These solutions can help bridge the gaps between WVD native deployments and Citrix/VMware.

| Solution                                                     | Description                  | Features                                                     |
| ------------------------------------------------------------ | :--------------------------- | :----------------------------------------------------------- |
| [Nerdio Manager for WVD](https://getnerdio.com/windows-virtual-desktop/) | Nerdio Manager for WVD       | Customer-hosted, smart autoscaling, image management         |
| [Wintellisys WVD Manager](https://wintellisys.com/using-wintellisys-wvd-manager-version-2-0/) | Wintellisys WVD Manager      | Health dashboards (WVD, FSLogix, Sessions), Cost analyzer, compliance dashboards, auto-scale policies, patch manager. |
| [NetApp CloudJumper](https://cloudjumper.com/cloud-workspace-for-azure/) | NetApp CloudJumper for Azure | Supports WVD and RDS, Live-scaling, workload scheduling, wake on demand, charge back models |

## Image Optimizations

### Optimization Tools

Optimizations should be run after all other software has been installed and after sysprep.

| Content                                                      | Description                                                  |
| ------------------------------------------------------------ | :----------------------------------------------------------- |
| [Virtual Desktop Optimization Tool (free)](https://github.com/The-Virtual-Desktop-Team/Virtual-Desktop-Optimization-Tool) | PowerShell-based tool                                        |
| [Base Image Script Framework (free)](https://eucweb.com/download-bis-f) | PowerShell-based tool that creates Group Policy to optimize. |
| [Citrix Optimizer (free)](https://support.citrix.com/article/CTX224676) | GUI and PowerShell-based tool that has rollback and customization. |
| [Base Image Script Framework (free)](https://flings.vmware.com/vmware-os-optimization-tool) | GUI an tool that has rollback and customization.             |

### Image tips

- [Skip "Modules Installer"](https://www.ciraltos.com/please-wait-for-the-windows-modules-installer/) - [@Ciraltos](https://twitter.com/Ciraltos) shows the when you should and how to skip this time-consuming step when creating images.

## MSIX / App Attach

- [Practical guide to FSLogix Containers](https://stealthpuppy.com/fslogix-containers-capacity/)
- [MSIX Hero](https://msixhero.net/documentation/) - Manage MSIX packages
- [MSIX AppAttach: Adding applications (Youtube, Stefan Georgiev)](https://www.youtube.com/watch?v=aFqh4a3Bss0)
- [MSIX AppAttach: Installing certificates (Youtube, Stefan Georgiev)](https://www.youtube.com/watch?v=fHP9RmaKiDM)
- [CIMUTIL](https://github.com/RMITBLOG/MSIX_APP_ATTACH) - Mount/Dismount pre-packaged .cim files. Requires [registration key](https://ryanmangansitblog.com/cimutil-key-registration/)

### 3rd party software

- [appCure: Application capture](https://www.appcure.io/) - Can create MSIX packages without installation media.
- [MSIX to VDM Solution](https://www.appattach.co.uk/) - Create WVD App Attach disks, extract certificates, convert App-V to MSIX.

## Storage / FSLogix

- [Create profile containers (Azure NetApp Files)](https://docs.microsoft.com/azure/virtual-desktop/create-fslogix-profile-container)
- [FSLogix IOPS Sizer](https://github.com/RMITBLOG/FSLogix)
- [FSLogix Profile Containers Redirections script](https://github.com/aaronparker/FSLogix/tree/main/Redirections) - PowerShell script to generate a list of folder redirections in XML format. This repo includes a suggested list of redirections (caches and temp files for common applications).
- [DistributeContainerShares.ps1](https://github.com/JamesKindon/Citrix/blob/master/FSLogix/DistributeContainerShares.ps1) - Sets the order of *FSLogix Share Locations* by available space to distribute file share assignments to users more evenly.

### FSLogix maintenance

- [FSLogix Shrink Disk(Jim Moyle)](https://github.com/FSLogix/Invoke-FslShrinkDisk) - Used on dynamically expanding disks. PowerShell
- [FSLogix Profile Compacting Tool](http://www.citrixirc.com/?p=1052) - GUI tool (.NET 4.5) for compacting dynamically expanding disks.
- [FSLogix Container Size User Warning](https://github.com/Mohrpheus78/FSLogix) - PowerShell script that can be run on logon to warn users that their profile size is near its limit.
- [FSLogix File Stats(Get-FileStats.ps1)](https://github.com/aaronparker/FSLogix/tree/main/Stats) - Reports FSLogix container usage, owner, last accessed, and size.

## Extensions

- [Universal Print (preview)](https://aka.ms/up_trynow)

## Settings / Best Practices / Tips

- [RDP Settings explained (WVDLogix.net)](https://wvdlogix.net/wvd-rdp-properties-explained)
- [Using OneDrive with RemoteApp](https://www.robinhobo.com/how-to-start-onedrive-and-automatically-sign-in-when-using-a-remoteapp-in-windows-virtual-desktop-wvd/)
- [Prevent Google redirection](https://pedholtlab.com/how-to-prevent-google-redirect-in-azure-virtual-desktop/) - Google redirects based on the region the VM is hosted which may not always match where the user is coming from.

## Additional Resources

| Content | Description |
| -----------------|:-------------|
| [Set drain mode via PowerShell](https://www.nielskok.tech/windows-virtual-desktop/wvd-set-drain-mode-powershell/) | Set drain mode blog post by Niels Kok |
| [Connection Experience Indicator](https://bramwolfs.com/2020/03/11/connection-experience-indicator-for-rds-wvd/) | Tool to inform users of their experience on Remote Desktops|
| [Script: Reboot 'Need Assistance' Hosts](https://blog.nicholasrogoff.com/2020/09/14/reboot-all-the-vms-in-a-windows-virtual-desktop-host-pool-safely/) | PowerShell Script to safely reboot Session Hosts which 'Need Assistance.'|
| [Automation: WVD VM Control](https://xenithit.blogspot.com/2020/08/how-to-power-on-your-windows-virtual.html) | [Solution](https://github.com/3tallah/DOCs/tree/master/Azure/WindowsVirtualDesktop/WVDVMControl) that uses PowerApp and Flow to start or stop VM. |
| [Shadow User Sessions](https://xenithit.blogspot.com/2020/06/how-to-shadow-across-multiple-host_22.html) | How to shadow user sessions|
| [Enabling Teams (Microsoft Docs)](https://docs.microsoft.com/azure/virtual-desktop/teams-on-wvd) | Enable Microsoft Teams (Official)|
| [Enabling Teams (Community tool)](https://ryanmangansitblog.com/2020/08/07/configuring-microsoft-teams-for-windows-virtual-desktop-wvd/) | Tool to enable Microsoft Teams (Community)|

## Other VDI resources

- [Linux Virtual Desktops on Azure](https://docs.microsoft.com/azure/architecture/example-scenario/infrastructure/linux-vdi-citrix)

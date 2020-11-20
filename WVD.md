# Windows Virtual Desktop

## List of lists

[Bart Roels GitHub](https://github.com/BartRoels/WVD/) - List of WVD learning resources and on-demand sessions.

## MSIX / App Attach

[MSIX Hero](https://msixhero.net/documentation/) - Manage MSIX packages

## WVD Enablement Learning Resources

The following table contains links to learning resources.

| Content | Description |
| -----------------|:-------------|
| [Windows Virtual Desktop What's New](https://aka.ms/wvdwhatsnew)| WVD What's New |
| [Windows Virtual Desktop Learning Path - Public](https://docs.microsoft.com/learn/paths/m365-wvd/)| WVD Learning Path |
| [Windows Virtual Desktop (Microsoft Cloud Workshop)](https://github.com/dwnatwick/MCW-Windows-Virtual-Desktop)| Microsoft Cloud Workshop hands-on labs |
| [Azure Academy (WVD Playlist)](https://aka.ms/AzureAcademy-WVD)| Azure Academy WVD Playlist |

## WVD Management

The following table shows partner solutions that can help manage WVD deployments. These solutions can help bridge the gaps between WVD native deployments and Citrix/VMware.

| Solution | Description | Features |
| -----------------|:-------------|:-------------|
| [Nerdio Manager for WVD](https://getnerdio.com/windows-virtual-desktop/)| Nerdio Manager for WVD | Customer-hosted, smart autoscaling, image management |
| [Wintellisys WVD Manager](https://wintellisys.com/using-wintellisys-wvd-manager-version-2-0/)| Wintellisys WVD Manager | Health dashboards (WVD, FSLogix, Sessions), Cost analyzer, compliance dashboards, auto-scale policies, patch manager. |
| [NetApp CloudJumper](https://cloudjumper.com/cloud-workspace-for-azure/)| NetApp CloudJumper for Azure | Supports WVD and RDS, Live-scaling, workload scheduling, wake on demand, charge back models |

## Image Optimizations

These options are listed in order from most preferred to least preferred when MCS is running the tool for the customer. Optimizations should be run after all other software has been installed and after sysprep. Note: Microsoft does not provide support for these tools.

| Content | Description |
| -----------------|:-------------|
| [Virtual Desktop Optimization Tool (free)](https://github.com/The-Virtual-Desktop-Team/Virtual-Desktop-Optimization-Tool) | PowerShell-based tool |
| [Base Image Script Framework (free)](https://eucweb.com/download-bis-f) | PowerShell-based tool that creates Group Policy to optimize. |
| [Citrix Optimizer (free)](https://support.citrix.com/article/CTX224676) | GUI and PowerShell-based tool that has rollback and customization. |
| [Base Image Script Framework (free)](https://flings.vmware.com/vmware-os-optimization-tool) | GUI an tool that has rollback and customization. |

## Additional Resources

| Content | Description |
| -----------------|:-------------|
| [Set drain mode via PowerShell](https://www.nielskok.tech/windows-virtual-desktop/wvd-set-drain-mode-powershell/) | Set drain mode blog post by Niels Kok |
| [Connection Experience Indicator](https://bramwolfs.com/2020/03/11/connection-experience-indicator-for-rds-wvd/) | Tool to inform users of their experience on Remote Desktops|
| [Script: Reboot 'Need Assistance' Hosts](https://blog.nicholasrogoff.com/2020/09/14/reboot-all-the-vms-in-a-windows-virtual-desktop-host-pool-safely/) | PowerShell Script to safely reboot Session Hosts which 'Need Assistance.'|
| [Shadow User Sessions](https://xenithit.blogspot.com/2020/06/how-to-shadow-across-multiple-host_22.html) | How to shadow user sessions|
| [Enabling Teams (Microsoft Docs)](https://docs.microsoft.com/azure/virtual-desktop/teams-on-wvd) | Enable Microsoft Teams (Official)|
| [Enabling Teams (Community tool)](https://ryanmangansitblog.com/2020/08/07/configuring-microsoft-teams-for-windows-virtual-desktop-wvd/) | Tool to enable Microsoft Teams (Community)|

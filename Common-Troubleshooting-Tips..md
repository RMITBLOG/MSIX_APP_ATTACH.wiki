# TroubleShooting MSIX App Attach

1. Ensure you have the certificate installed on the Session host or device you wish to use the MSIX or MSIX Image.

   On WVD you may see the following error if the certificate is not installed:

   `ActivityId: <ActivityId> Error: The MSIX Application metadata expand request failed on all Session Hosts that it was sent to. Session Host: 
   <hostname>, Error: App contains untrusted signature.Session Host: <hostname>, Error: App contains untrusted signature. (Code: 400) 	 `

   Follow the guidance here to install certificates [Install Certs for MISX app attach](https://docs.microsoft.com/en-us/azure/virtual-desktop/app- 
   attach#install-certificates)

2. If the MSIX image does not register on the session host, check to see if the same package already exists as an MSIX.
3. If you have issues with the MSIX package after registration, you can reset the app through "Add & Remove Programs" or deregistering and registering again.
4. Always check Event viewer - this usually helps identify the root cause quickly. 
5. If you get a disk error, this is usually due to the MSIX image (VHD/VHDX) already being attached (mounted).
6. IF CIMFS MSIX images do not work (application error), try using VHD/VHDX.
7. Use Windows 10 Build 2004 onwards to use MSIX app attach. [General release](https://ryanmangansitblog.com/2021/01/29/understanding-whats-general-release-and-whats-supported-for-msix-and-msix-app-attach/)
8. Problems with Azure Files?  troubleshooting document available [Here](https://aka.ms/addsStepByStep). 
9. Syncing the Session Host group to Azure AD. Stefan Georgiev has a useful script that will help speed things along. [Force Sync](https://github.com/stgeorgi/msixappattach/tree/master/force%20AD%20DS%20to%20Azure%20AD%20sync)

`[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
Find-PackageProvider -Name "Nuget" -AllVersions
Install-PackageProvider -Name "Nuget"
Import-Module –Name "C:\Program Files\Microsoft Azure AD Sync\Bin\ADSync" -Verbose
get-module
get-command -module adsync
Start-ADSyncSyncCycle -PolicyType Delta`

10. The total process of accessing and mounting an MSIX image from a storage repo must be less than 400ms. For Windows Virtual Desktop, its recommended that the storage resides in the same region as the session hosts.

11. (WVD) MSIX app attach uses MSIX images stored on a file share must have the following configured: 
•	all VMs computer/system accounts in the host pool must have access to the share via group.
•	The share should be located as close as possible to the session host (same region, same resource group) 


[MSIX MGR Console App](https://aka.ms/msixmgr)

**Enable Hyper-V on your Packaging Machine to create Virtual Disks:**
`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All `

_"Please note that currently, you can only create CIMFS (cim) images using Build version 20h2 Windows 10. This issue only affects the MSIX MGR console app. Third-party tools are not affected."_

***

MSIX Hero - Open-source tool [find out more](https://msixhero.net/)

MSIX Hero is a free open-source tool you can use to create VHD MSIX images for MSIX app attach. The tool also spits out Powershell scripts so you can test once the MSIX image is created.

***
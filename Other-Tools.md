
[MSIX MGR Console App](https://aka.ms/msixmgr)

**Enable Hyper-V on your Packaging Machine to create Virtual Disks:**
`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All `

_"Please note that currently, you can only create CIMFS (cim) images using Build version 20h2 Windows 10. This issue only affects the MSIX MGR console app. Third-party tools are not affected."_

***

MSIX Hero - Open-source tool [find out more](https://msixhero.net/)

MSIX Hero is a free open-source tool you can use to create VHD MSIX images for MSIX app attach. The tool also spits out Powershell scripts so you can test once the MSIX image is created.

***

[MSIXAACT (Community Tool)](https://github.com/RMITBLOG/MSIX_APP_ATTACH/wiki/Getting-started-with-MSIXAACT)

This is a free tool I created to create MSIX images for VHD/VHDX/CIMFS. This Tool also supports mounting and unmounting CIMFS images enabling you to test CIMFS MSIX images. 
# VHD / VHDX / CIM - Which one do I choose

CIMFS offers much lower host resource consumption which is useful for enterprise organisations. I am yet to see any significant performance gains using CIMFS over the Virtual disks. 

## Do all applications work with CIMFS. 

I was hoping that this was the case. Sadly not all MSIX packages work with CIMFS. I have only found one application to date which is an opensource game.

I have created a quick video to show the application working when running natively as an MSIX and as a VHDX MSIX image and then the CIMFS image failing. 

I used EtherApps Forge for smoke testing the App attach packages. 

Read more on EtherApps Forge here: [EtherApps Forge](https://www.efficientether.co.uk)

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20App%20attach%20Community%20Tooling/Images/CIMFS%20fail.gif?raw=true)
***

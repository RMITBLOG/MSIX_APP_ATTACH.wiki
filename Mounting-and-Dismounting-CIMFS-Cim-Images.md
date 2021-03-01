Mounting a CIMFS Cim image is much different from a traditional virtual disk. 

There are a few differences including the fact a mounted CIMFS cim image does not appear in the devices and disk management MMC's.

When mounting a CIM, it's much harder to identify and determine as you are required to find the volume guid. This Volume guid is also used to unmount the CIM Image. Some may not know, but you can mount a CIMFS image as a drive letter or a volume guid. the MISXAACT tooling allows you to do both.

To get started with mounting a CIMFS Cim image, simply select the cim from the file directory using the CIMFS mount / Dismount tool built into the MSIX Community tooling app.

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20App%20attach%20Community%20Tooling/Images/20210228-Screenshot-854-Ryan.jpg?raw=true)

You will note that there is a checkbox for mount volume guid only. If want a drive letter, ensure that the check box remains unticked. 

To dismount the cim image, all you need to do is click dismount. If You mount a number of cims. You will need to use the PowerShell Module I created [get-mountpoints](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20App%20attach%20Community%20Tooling/CIMFS%20Powershell%20Module/get-mountpoints.msi) using the cmdlet get-cims to list all the mounted CIMFS images.

You would then copy all the volume guids one by one into the text box labelled mounted cim guid, and click dismount on each. This will dismount each mounted cim.

You can also do this using the CLI included in the install CIMmount.exe.

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20App%20attach%20Community%20Tooling/Images/20210301-Screenshot-856-Ryan.jpg?raw=true)

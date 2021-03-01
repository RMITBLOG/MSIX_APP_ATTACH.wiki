You can install the MSI for get-mountpoints from the install location of MSIXAACT.

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20App%20attach%20Community%20Tooling/Images/20210301-Screenshot-858-Ryan.jpg?raw=true)

Once installed. 

You should be able to use the Get-mountpoints cmdlet and the Get-cims cmdlet.

The get-mountpoints cmdlet output looks like this.

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20App%20attach%20Community%20Tooling/Images/20210301-Screenshot-859-Ryan.jpg?raw=true)

The only problem with this is, You cannot see the volume guid od mounted cims with drive letters. 

When using get-cims cmdlet this shows the volume guid to enable you to unmount using the cimmount cli tool or the gui.

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20App%20attach%20Community%20Tooling/Images/20210301-Screenshot-860-Ryan.jpg?raw=true)
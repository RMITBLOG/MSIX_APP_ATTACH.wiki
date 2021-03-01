You can install the MSI for get-mountpoints from the install location of MSIXAACT.

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20App%20attach%20Community%20Tooling/Images/20210301-Screenshot-858-Ryan.jpg?raw=true)

Once installed. 

You should be able to use the Get-mountpoints cmdlet and the Get-cims cmdlet.

The get-mountpoints cmdlet output looks like this.

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20App%20attach%20Community%20Tooling/Images/20210301-Screenshot-859-Ryan.jpg?raw=true)

The only problem with this is, You cannot see the volume guid od mounted cims with drive letters. 

When using get-cims cmdlet this shows the volume guid to enable you to unmount using the cimmount cli tool or the gui.

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20App%20attach%20Community%20Tooling/Images/20210301-Screenshot-860-Ryan.jpg?raw=true)

![](https://camo.githubusercontent.com/634f197a19af095e14572626906456d341dc4c90bd4d208e4e7bc1628155d88f/68747470733a2f2f7279616e6d616e67616e736974626c6f672e66696c65732e776f726470726573732e636f6d2f323031382f31302f63726f707065642d626c6f672d6c6f676f2d74656d706c6174652e706e673f773d32333626683d313834)
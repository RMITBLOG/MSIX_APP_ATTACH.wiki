Before we get started there a few things to note.

If using PowerShell, it is recommended that you code sign the scripts to avoid and execution policy issues. Failing that use the following on the test device before proceeding.

Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine

Create a folder and move all the script files including the config.json and CIM image into the folder.

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20App%20attach%20Community%20Tooling/Images/20210301-Screenshot-861-Ryan.jpg?raw=true)

Enter the packagename and volumeguid into the json config file. 

Ensure the CIMFS image is mounted or add to the script for staging.

Then run the stage and register scripts as an elevated admin. 

Your CIM application will then be staged and registered on the test device for use.

You can access these scripts using the MSIXAACT tool or via the following [Link.](https://github.com/RMITBLOG/MSIX_APP_ATTACH/tree/master/MSIX%20App%20attach%20Community%20Tooling/cimfs%20powershell%20scripts)

![](https://camo.githubusercontent.com/634f197a19af095e14572626906456d341dc4c90bd4d208e4e7bc1628155d88f/68747470733a2f2f7279616e6d616e67616e736974626c6f672e66696c65732e776f726470726573732e636f6d2f323031382f31302f63726f707065642d626c6f672d6c6f676f2d74656d706c6174652e706e673f773d32333626683d313834)
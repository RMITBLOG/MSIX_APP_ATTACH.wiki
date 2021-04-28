The Following should be excluded when using MSIX app attach on Windows Virtual Desktop and outside. 

Failing to include these exclusions, could result in performance bottlenecks or the failure of apps to the end-user.

* <MSIXAppAttachFileShare>*.VHD
* <MSIXAppAttachFileShare>*.VHDX
* \\storageaccount.file.core.windows.net\share**.VHD
* \\storageaccount.file.core.windows.net\share**.VHDX
* .CIM
* \\storageaccount.file.core.windows.net\share**.CIM

You can add exclusions to windows security using the following [guide](https://support.microsoft.com/en-us/windows/add-an-exclusion-to-windows-security-811816c0-4dfd-af4a-47e4-c301afe13b26#:~:text=Go%20to%20Start%20%3E%20Settings%20%3E%20Update,%2C%20file%20types%2C%20or%20process.)

To add an exclusion in PowerShell for Windows Defender the following:

`Set-MpPreference -ExclusionPath PATH\TO\FOLDER (\\storageaccount.file.core.windows.net\sharename)`

`Set-MpPreference -ExclusionExtension EXTENSION (.CIM/.VHD/.VHDX)`
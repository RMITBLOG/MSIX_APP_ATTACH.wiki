
For all those who want to deploy an MSIX app attach certificate (PFX) to Session hosts, I have created a quick script which pulls a certificate from Azure blob storage and installs using "Custom Script Extension"

Requirements:

1. Create a storage account with a blob container
2. Set the blob container to "Container (anonymous read access for containers and blobs"
3. Upload the cert and copy the URL.
4. Enter the required details for the script

* $Certpath = "https://xxxxx.blob.core.windows.net/cert/MyDevCert2.pfx" # - blob absolute path
* $Output = "C:\temp\MyDevCert2.PFX" # - Output path and name
* $password = "test1" # PFX Password


Download the script here: [MSIXAA Certificate install](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/Install%20Certs%20to%20WVD%20Session%20Hosts/MSIXAA_Cert_Install.ps1)

Deploy using [Custom Script Extension for Windows](https://docs.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-windows)


***

Using Powershell, you can script the deployment across multiple hosts

Set-AzVMCustomScriptExtension -ResourceGroupName <resourceGroupName> `
    -VMName <vmName> `
    -Location myLocation `
    -FileUri <fileUrl> `
    -Run 'myScript.ps1' `
    -Name DemoScriptExtension

**

[Download Script to run Custom Execution Script on Multiple Session Host VMs](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/Install%20Certs%20to%20WVD%20Session%20Hosts/MultiVM-SEC.ps1)
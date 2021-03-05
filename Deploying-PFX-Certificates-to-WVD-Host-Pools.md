
For all those who want to deploy an MSIX app attach certificate (PFX) to Session hosts, I have created a quick script which pulls a certificate from Azure blob storage and installs using "Custom Script Extension"

Requirements:

1. Create a storage account with a blob container
2. Set the blob container to "Container (anonymous read access for containers and blobs"
3. Upload the cert and copy the URL.
4. Enter the required details for the script

* $Certpath = "https://xxxxx.blob.core.windows.net/cert/MyDevCert2.pfx"
* $Output = "C:\temp\MyDevCert2.PFX"
* $password = "test1"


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

<#	
	.NOTES
	===========================================================================

	 Created on:   	05/03/2021 21:21
	 Created by:   	Ryan Mangan	
	 Organization: 	Ryan Mangansitblog.com	
	 Filename:     	MultiVM-SEC.ps1
	===========================================================================
	.DESCRIPTION
		Custom Script Extension on multiple Azure VMs
#>

## Complete Multiple Session Hosts in one Hit.


`param (`
	`$TenantId,`
	`$defaultSubscriptionId,`
	`$customScriptExtensionName,`
	`$scriptName,`
	`$storageAccountName,`
	`$storageAccountContainer,`
	`$storageAccountResourceGroup,`
	`$storageSubscriptionId`
`)`

`$VMs = Get-AzVM -ResourceGroupName TestGroup| # Customise how you like for WVD`

`Select-AzSubscription -SubscriptionId $storageSubscriptionId`

`$fileUri = @("https://$storageAccountName.blob.core.windows.net/$storageAccountContainer/$scriptName")`
`$settings = @{ "fileUris" = $fileUri };`
`$storageKey = (Get-AzStorageAccountKey -Name $storageAccountName -ResourceGroupName $storageAccountResourceGroup)[0].Value`
`$protectedSettings = @{ "storageAccountName" = $storageAccounttName; "storageAccountKey" = $storageKey; "commandToExecute" = "powershell -ExecutionPolicy Unrestricted -File $scriptName" };`

`Select-AzSubscription -SubscriptionId $defaultSubscriptionId`

`foreach ($vm in $VMs)`
`{`
	`Write-Output "Starting VM $($vm.Name)"`
	`Start-AzVm -ResourceGroupName "$($vm.ResourceGroupName)" -Name "$($vm.Name)"`
	`Write-OUtput "Working on vm $($vm.Name)"`
	`$extensions = (Get-AzVm -ResourceGroupName "$($vm.ResourceGroupName)" -Name "$($vm.Name)").Extensions`
	`foreach ($ext in $extensions)`
	`{`
		`if ($ext.VirtualMachineExtensionType -eq "CustomScriptExtension")`
		`{`
			`Write-Output "Removing CustomScriptExtension with name $($ext.Name) from vm $($vm.Name)"`
			`Remove-AzVMExtension -ResourceGroupName "$($vm.ResourceGroupName)" -VMName "$($vm.Name)" -Name $ext.Name -Force`
			`Write-Output "Removed CustomScriptExtension with name $($ext.Name) from vm $($vm.Name)"`
		`}`
	`}`
	`Write-Output "$customScriptExtenstionName installation on VM $($vm.Name)"`
	
	`Set-AzVMExtension -ResourceGroupName "$($vm.ResourceGroupName)" ``
					  `-Location "$($vm.Location)" ``
					  `-VMName "$($vm.Name)" ``
					  `-Name "$customScriptExtenstionName" ``
					  `-Publisher "Microsoft.Compute" ``
					  `-ExtensionType "CustomScriptExtension" ``
					  `-TypeHandlerVersion "1.10" `    ``
					  `-Settings $settings    ``
					  `-ProtectedSettings $protectedSettings`
	
	`Write-Output "---------------------------"`
`}`
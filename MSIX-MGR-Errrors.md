
Here are a few error codes from the MSIXMGR tool. This will help you diagnose some of the problems you may face.

Error | Description
------------- | -------------
0x8bad0003  | Target VHD(x) or CIM file is too small to fit the expanded MSIX package. Increase the size of the VHD(x) or CIM file. 
0x8007007b  | Bad input parameter. The destination folder does not exist. 
 0x8bad0001 | Bad input parameter. Source MSIX package cannot be found. 
0x8bad0071  | MSIXMGR must be run in an elevated mode as it must have the permissions to apply ACLs. 
0x800B010A  | The certificate used to repackage/compile the application is not present on the session host or its not in Trusted People  
0x80070522  | MSIXMGR must be run in an elevated mode as it must have the permissions to apply ACLs 
0x80070050  | Creating the VHD(X) file  c:\temp\<PackageName>.vhdx failed with HRESULT 0x80070050The destination file already exists. 
0x80070003  | MSIXMGR cannot find the specified path. MSIXMGR does not create folders to host the CIM.  
0x80070057  | [WARNING] The following packages from C:\temp\<PackageName>.vhdx failed to get unpacked. Please try again: Failed with HRESULT 0x80070057 when trying to unpack C:\temp\<PackageName>.vhdx  Please confirm the given package path is an .appx, .appxbundle, .msix, or .msixbundle file This is by design MSIXMGR can only use .appx, .appxbundle, .msix, or .msixbundle as input. 
0x80070057 | Creating the CIM file  <PackagePath.cim> failed with HRESULT 0x80070057  This error happens when the CIM file size is too small to host the payload. 

 
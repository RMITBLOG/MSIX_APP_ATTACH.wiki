# Summary tips to get you started with WVD MSIX App Attach

1. Create a group in active directory and then add the session hosts as members of that group.
2. Sync the group to Azure AD.
3. restart your session hosts so they pick up the membership.
4. Within the Azure storage under (IAM) add the AD DS group with the role of Storage File Data SMB Share Contributor permissions.
5. Open the file share and ensure you add the group to the properties > security section of the fileshare.  [read more here](https://docs.microsoft.com/en-us/azure/storage/files/storage-files-identity-ad-ds-configure-permissions#configure-windows-acls-with-windows-file-explorer)


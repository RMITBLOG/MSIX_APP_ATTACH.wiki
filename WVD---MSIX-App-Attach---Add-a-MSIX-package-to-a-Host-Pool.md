# Adding an MSIX package to a Host Pool within Windows Virtual Desktop

To add an MSIX package to a Windows Virtual Desktop Host pool you need to ensure the all the prerequisites have been completed and checked. 

## Pre-reqs

* The required code signing certificate is installed on each session host within the Host pool.
* Azure files is configured correctly and the machine has the appropriate permissions to read the files within the file share.
* The session Hosts within the Host pool are powered on. 

_"Please check the other pages within the WIKI for how to configure Azure files and Install Certificates on Session Hosts"_

## Adding an MSIX package to the Host pool

Once all the prereqs are complete and out of the way, you are then ready to start adding MSIX packages to the Host pool.


Step one, go to the host pool in question.

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/Wiki%20images/Add%20a%20MSIX%20package/addaMSIXpackage.jpg)

1. Within the Host Pool, select the MSIX Packages icon in the left-hand panel.
2. Click the add button on the centre menu bar
3. Enter the MSIX image path. (Typically Azure files is used or Azure Netapp files.)

Step two, Select the MSIX package, provide a display name, choose a registration type and state.

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/Wiki%20images/Add%20a%20MSIX%20package/addaMSIXpackage2.jpg)

1. To get this far, your MISX image path is correct. Check you have entered the correct absolute path.
2. Select the required MISX Package
3. Choose the registration type, on-demand or logon blocking.
4. Choose the state, inactive or active. 

Once complete click add.

### ## Registration type info:

* On-demand registration postpones the full registration of the MSIX application until the user starts the application. This is the registration type we recommend you use.
* Log on blocking only registers while the user is signing in. We don't recommend this type because it can lead to longer sign-in times for users.

### State info:

* The Active status lets users interact with the package.
* The Inactive status causes Windows Virtual Desktop to ignore the package and not deliver it to users.



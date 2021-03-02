

Scenario |	Query 
--------- | -------- |
MSIX container 	| An MSIX container is where MSIX apps are run. To learn more, see MSIX containers. 
MSIX application | 	An application stored in an .MSIX file. 
MSIX packages | 	An MSIX package is an MSIX file or application 
MSIX share | 	An MSIX share is a network share that holds expanded MSIX packages. 
MSIX shares | support SMB 3 or later. Applications get staged from this MSIX share without having to move application files to the system drive. 
MSIX image | 	An MSIX image is a VHD, VHDx, or CIM file that contains one or more MSIX packaged applications. Each application is delivered in the MSIX image using the MSIXMGR tool. 
Repackage | 	Repackaging takes a non-MSIX application and converts it into MSIX using the MSIX Packaging Tool (MPT). For more information, see MSIX Packaging Tool overview. 
Expansion | 	Expanding an MSIX package is a multi-step process. Expansion takes the MSIX file and puts its content into a VHD(x) or CIM file. 
Upload an MSIX package | 	Uploading an MSIX package involves uploading the VHD(x) or CIM that contains an expanded MSIX package to the MSIX share. In Windows Virtual Desktop, uploads happen once per MSIX share. Once you upload a package, all host pools in the same subscription can reference it. 
Add MSIX package to a host pool | 	In Windows Virtual Desktop, adding an MSIX package links it to a host pool. 
Publish an MSIX package | 	In Windows Virtual Desktop, a published MSIX package must be assigned to an Active Directory Domain Service (AD DS) or Azure Active Directory (Azure AD) user or user group. 
Staging | 	Staging involves two things: Mounting the VHD(x) or CIM to the VM. Notifying the OS that the MSIX package is available for registration. 
Registration |	Registration makes a staged MSIX package available for your users. Registering is on a per-user basis. If you haven't explicitly registered an app for that specific user, they won't be able to run the app. There are two types of registration: regular and delayed. 
Delayed registration |	In delayed registration, each application assigned to the user is only partially registered. Partial registration means that the Start menu tile and double-click file associations are registered. Registration happens while the user signs into their session, so it has minimal impact on the time it takes to start using Windows Virtual Desktop. Registration completes only when the user runs the application in the MSIX package. Delayed registration is currently the default configuration for MSIX app attach. 
Dregeristration | Deregistration removes a registered but non-running MSIX package for a user. Deregistration happens while the user signs out of their session. During deregistration, MSIX app attach pushes application data specific to the user to the local user profile. 
Destage | Destaging notifies the OS that an MSIX package or application that currently isn't running and isn't staged for any user can be unmounted. This removes all reference to it in the OS. 

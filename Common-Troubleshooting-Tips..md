# TroubleShooting MSIX App Attach

1. Ensure you have the certificate installed on the Session host or device you wish to use the MSIX or MSIX Image.
2. If the MSIX image does not register on the session host, check to see if the same package already exists as an MSIX.
3. If you have issues with the MSIX package after registration, you can reset the app through "Add & Remove Programs" or deregistering and registering again.
4. Always check Event viewer - this usually helps identify the root cause quickly. 
5. If you get a disk error, this is usually due to the MSIX image (VHD/VHDX) already being attached (mounted).
6. IF CIMFS MSIX images do not work (application error), try using VHD/VHDX.
7. Use Windows 10 Build 2004 onwards to use MSIX app attach.

To speed up or delay the interval of the rdagent which checks for new packages available for a session host. You can modify the following key to speed up or delay the check. 

This check is in order of minutes. 

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\RDInfraAgent\MSIXAppAttach]
"PackageListCheckIntervalMinutes"=dword:00000001


**PowerShell Way:**

Get-Item -path HKLM:\SOFTWARE\Microsoft\RDInfraAgent\MSIXAppAttach

Set-Itemproperty -path 'HKLM:\SOFTWARE\Microsoft\RDInfraAgent\MSIXAppAttach' -Name 'PackageListCheckIntervalMinutes' -value '00000001'


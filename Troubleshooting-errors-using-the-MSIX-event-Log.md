# MSIX and MSIX App attach Event log troubleshooting

To simplify the troubleshooting process for MSIX and MSIX App attach. I created a tool that shows the event logs as well as allows you to export and clear.

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20Event%20Log%20tool/View%20MSIX%20Logs.jpg)

The tool should be run as an admin when clearing event logs. 

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20Event%20Log%20tool/View%20Logs.jpg)

Reviewing the event logs allows you to understand why an MSIX package or an MSIX image (with packages contained) fails to install, run, stage, register. 
You can also see the total time of registration to get an idea of how long applications take to register for a specific user. 

## Using the event log

As shown in the screenshot below, you can see the application registration time. This is one of the useful features of using the event log. you can see how log each application takes to register for the user. 

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20Event%20Log%20tool/Using%20the%20Eventlog.jpg)


##Quick Demo

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20Event%20Log%20tool/Demo%20of%20event%20log%20tool.gif)


## Application Download 

You can access the application here: [ViewMSIXLogs.exe](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20Event%20Log%20tool/View%20MSIX%20logs.exe)

## Update 03/04/2021 - Added MSIX App Attach for WVD Event log to the tooling


Added the feature of reviewing MSIX app attach logs for Windows Virtual Desktop. 

![](https://github.com/RMITBLOG/MSIX_APP_ATTACH/blob/master/MSIX%20Event%20Log%20tool/View%20MSIX%20logs.exe.md5)

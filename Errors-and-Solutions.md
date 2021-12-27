# ERROR GUIDE

## Synopsis

There have been a few issues for me, when I tried to make this overlay run successfully. Since nothing was working for me after I followed the setup manual, I followed the manual again but instead of running the _.bat_ files from File Explorer I ran them from PowerShell to see any potential error messages. I would like to share my experience and solutions that I have found.

## Useful links

[Open PowerShell](https://superuser.com/questions/1309679/open-powershell-as-administrator-at-current-file-explorer-directory-keyboard-sho)<br>
[Check script run permissions ](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-executionpolicy?view=powershell-7.2)<br>
[Change script run permissions](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-7.2)<br>
[Unblock file](https://www.thewindowsclub.com/fix-windows-blocked-access-file)<br>
[Create Error Logs](https://stackoverflow.com/a/60460601/3422034)<br>
[Notepad++ for editing](https://notepad-plus-plus.org/downloads/)<br>

## Errors

* General debugging

Create paths for error logs. Some errors is possible to get from the PowerShell, however not the specific errors from the third party apps. The best approach is to create paths for the logs and use also these logs for debugging. First create new folder in the CurrentSong directory and name it _logs_. The general commands to create paths for logs for the _nssm.exe_ are the following: <br>
`nssm set [SERVICE_NAME] AppStdout [APP_PATH_INSTALL]\logs\service.log` <br> 
`nssm set [SERVICE_NAME] AppStderr [APP_PATH_INSTALL]\logs\service-error.log` <br>
for me specifically I typed: <br>
`.\nssm set CurrentSong AppStdout C:\NoSpaceDirectory\CurrentSong\logs\service.log` <br>
`.\nssm set CurrentSong AppStderr C:\NoSpaceDirectory\CurrentSong\logs\service-error.log` <br>

* File cannot be loaded because running scripts is disabled on this system

After unsuccessful attempt to setup the Current Song overlay I first checked the Services list in Windows. I could not find _CurrentSong_ service in the list. So I opened the admin PowerShell in the Current Song folder location, tried to run the _setup.ps1_ from there and ran into this error. So the first issue to solve is to set have permissions to run unofficial scripts. As I learned the default is that Windows does not allow to run any PowerShell scripts that are not verified. First check the current permissions. Open PowerShell as Administrator and type command <br>
`Get-ExecutionPolicy -List` <br> 
The line we are interested in is _CurrentUser_. If there is any other value than _RemoteSigned_, then you probably want to change it. My default policy was _Undefined_ in all scopes which means it takes default Windows settings which is _Restricted_. To change policy to _RemoteSigned_ in the _CurrentUser_ scope run this command <br>
`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` <br>
The last step to successfully run all scripts is to manually unblock the downloaded _.zip_ file with this overlay source code. Right-click on the downloaded file, for me it was _build-master-d52571a.zip_, click on Properties, then check the checkbox on the bottom labeled _Unblock_, then click on Apply and close the dialog. Now extract the _.zip_ into a chosen folder.

* File is not recognized

I am not sure the exact wording of the error, however it was clear that there was a problem with spaces in the folder names. The setup file I tried to run was located in _"..\Stream OBS\CurrentSong\"_ but the path that the error message showed ended with the space. The error looked something like this, _"..\Stream" is not recognized.._. I solved this issue by extracting the whole overlay from the downloaded _.zip_ to a location with no spaces in the namespace. My choice was _"C:\NoSpaceDirectory\CurrentSong"_.

* ".config" file not found

I have already made a pull request for this. The issue is that in the source files there exists _config.json.example_ file but the _setup.ps1_ script wants _.config.example_ file. It is needed however to keep the file _config.json.example_ because it is used by _deno.exe_. So to fix this open file _setup.ps1_ (do not mistake for _setup.bat_) in editor and change the second line from: <br>
`$configFile = ".config";`<br>
to: <br>
`$configFile = "config.json";`

* Unexpected status SERVICE_PAUSED in response to START control

This was not precisely an error message it was an output from the _nssm.exe_ third party app I believe. When I went to services list in Windows the CurrentSong service was in state _Paused_. Neither _start.bat_ nor _restart-service.bat_ worked to fix it. This can be caused by many issues: missing files, incorrect paths. The best is to fetch the error logs mentioned in the first bullet point and they should guide you to finding the problem. The link with error logs setup contains entries from other users with different issues connected to this SERVICE_PAUSED issue.
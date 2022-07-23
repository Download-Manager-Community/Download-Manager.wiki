# Download Manager Wiki
_**This wiki is under construction! It will be updated as regularly as possible.**_
## Installer
The Download Manager installer will start at this screen:

<img src="https://github.com/Soniczac7/Download-Manager/blob/master/.github/images/InstallerLocation.png?raw=true" width="255px" height="246px">

If the installer was not started as administrator it will first request administrator privileges. If denied the installer will close.

Administrator privileges are required for some of the components of the installer like creating desktop or start menu shortcuts or installing to a certain path like Program Files which requires administrator to write to.

### Location Page
The first page of the installer is the location page. It has a default path of `C:\Download Manager\` but can be set to anything. If a folder doesn't exist where you have specified in the path it will create a folder for you.

The button with the `...` can be used to select a folder if you do not want to type in the folder manually.

### Components Page
The components page contains 2 items.

1. Create a desktop shortcut
2. Create a start menu shortcut

The desktop shortcut will create a shortcut to Download Manager in the common desktop directory (usually `C:\Users\Public\Desktop\`). This shortcut will then be put on every user's desktop and any new user's desktop by Windows.

The start menu shortcut will create a shortcut a shortcut to Download Manager in the common start menu directory (usually `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\`). This shortcut will then be put in every user's start menu and any new user's start menu by Windows.

### Licence Page
After next is clicked the installer will download the latest license from the repository and will display the license in the window in which you must accept to proceed with the installation.

If the license cannot be downloaded the installer will get a local version of the license in case the computer is offline which you still have to accept to proceed with the installation.

### Installaton Errors
If any installation errors occur please create a [bug report](https://github.com/Soniczac7/Download-Manager/issues/new?assignees=&labels=bug&template=bug_report.md&title=).
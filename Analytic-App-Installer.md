# Beyond Alteryx Macros - Creating an Analytic App Installer for the Abacus AddIn

![Final installer](assets/analytic-app-installer/installer.jpg)

This started out as a fun experiment to see if it was possible to replace the current PowerShell based installer for the [Alteryx Abacus](https://github.com/jdunkerley/AlteryxFormulaAddOns/) function library with an Analytic App, but I like the result so think this will be the new installer for it! Along the way used some GitHub REST APIs and a few tricks for building Analytic Apps in Alteryx.

The final installer is available either from [DropBox](https://www.dropbox.com/s/k1mxuil6a3iavgr/Installer.yxwz?dl=0) or [GitHub](https://github.com/jdunkerley/AlteryxFormulaAddOns/blob/master/Installer.yxwz) (right click on Raw and Save Link As... to download from here).

*The new installer has currently only been tested on Windows 10 in v11.7 of Alteryx.*

### Goals

Currently the PowerShell installer does the following:

- Find Alteryx install locations (both User and Admin installs)
- Unblock the files for the add in (as downloaded from the web, Windows blocks by default)
- Copy the files into the `FormulaAddin` folder inside the install directory
- Promote to Administrator to get round UAC (regardless of whether there is an Admin install)

The batch file version is exactly the same but written as a batch file. In addition there are uninstall scripts as well which remove the xml and dll files as needed.

The goal for analytic app takes this process a little further:

- Single Analytic App to install / uninstall current and previous versions
- Obtain release versions from GitHub
- Automatic download of release zip
- Download and view of PDF manual
- Only elevate to Administrator if needed
- List of files to be uninstalled controlled from GitHub (so no new workflow if new file added)

In addition for compatibility reasons I want to minimise the use of PowerShell and keep as much as possible within Alteryx. The current version only uses PowerShell to elevate to administrator at the end and to expand the zip file. I plan to do another version which will download 7zip's executable and use that to expand the zip.

### Getting Version List

![Workflow to download the release list](assets/analytic-app-installer/getting-release-list.jpg)

GitHub has a REST API for accessing the [list of releases](https://developer.github.com/v3/repos/releases/). This will return a list of releases in JSON format:

```json
[
  {
    "url": "https://api.github.com/repos/jdunkerley/AlteryxFormulaAddOns/releases/7310783",
    "assets_url": "https://api.github.com/repos/jdunkerley/AlteryxFormulaAddOns/releases/7310783/assets",
    "upload_url": "https://uploads.github.com/repos/jdunkerley/AlteryxFormulaAddOns/releases/7310783/assets{?name,label}",
    "html_url": "https://github.com/jdunkerley/AlteryxFormulaAddOns/releases/tag/v1.3",
    "id": 7310783,
    "tag_name": "v1.3",
    "target_commitish": "master",
    "name": "Roman Numerals, Student T, Chi Squared and a few other bits",
    "draft": false,
    "author": {...},
    "prerelease": false,
    "created_at": "2017-08-07T21:17:54Z",
    "published_at": "2017-08-07T21:40:27Z",
    "assets": [...],
    "tarball_url": "https://api.github.com/repos/jdunkerley/AlteryxFormulaAddOns/tarball/v1.3",
    "zipball_url": "https://api.github.com/repos/jdunkerley/AlteryxFormulaAddOns/zipball/v1.3",
    "body": ...
  }, ...
]
```

The workflow downloads the list of releases for [the Abacus addins](https://api.github.com/repos/jdunkerley/AlteryxFormulaAddOns/releases) and then parses out the `name`, `tag_name` and `url` out of the JSON for each release. Using a standard Alteryx macro trick it then cross-tabs these so that the `tag_name` becomes a column header. 

![Versions](assets/analytic-app-installer/version-table.jpg)

This can then be fed into a drop-down interface tool allowing the user to pick the version they want to install. In order to support uninstalling it also adds an 'Uninstall' column:

![Version List](assets/analytic-app-installer/version-list.jpg)

### Alteryx Install Location

![Getting Install Paths](assets/analytic-app-installer/getting-install-paths.jpg)

The next section of the workflow needs to find the installation location of Alteryx. Steeling from the techniques used in the PowerShell version, this can be read from the registry:

- **Admin Install**: `HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\SRC\Alteryx`
- **User Install**: `HKEY_CURRENT_USER\SOFTWARE\SRC\Alteryx`

Using a formula tool, Alteryx can read the value from the registry using the [ReadRegisgtryString](https://help.alteryx.com/10.6/index.htm#Reference/Functions.htm#Specialized) function. Eliminating empty string determines the install locations of Alteryx on the machine. This is then presented to the users as a list box (again by converting from rows to columns) allowing them to specify which version of Alteryx to install into.

![Getting Install Paths](assets/analytic-app-installer/listbox.jpg)

One small trick is done on this to allow for the user selecting not to install anywhere. An extra `Temp` column is added. In this case, the analytic app will download the release and just display the function manual. 

### Creating the Uninstall script

The first part of the process creates a list of files that it wants to uninstall and then uses this to create a set of batch file commands.


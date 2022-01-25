Before the data can be shown on the map, it must be copied from the phone and imported into a local database.

## Overview ##
There are two ways to retrieve the database from your phone

* Rooted phone, [LlamaLab Automate](https://llamalab.com/automate/), and Google Drive
* USB cable and ADB Backup

## Automate Flow ##
Rooted phones only.

An included Automate flow extracts the Cellmapper database and uploads it to Google Drive where it can be imported.

The flow only uploads the points which have been recorded since the last time the flow ran. This significantly reduces the time it takes to do the upload.

### Setting up the Automate flow ###
1. Root your phone
   * This copies the raw Cellmapper database directly from its working directory, and root access is needed to do that.
2. Create a directory named `Cellmapper` at the root of your Google Drive account
3. Install [Automate](https://llamalab.com/automate/) from the [Google Play Store](https://play.google.com/store/apps/details?id=com.llamalab.automate)
4. Download and import the [`Upload Cellmapper.flo`](https://github.com/eicednefrerdushdne/cellmapper-extensions/blob/main/Upload%20Cellmapper.flo) flow into Automate
5. Open the flow in editing mode, scroll to the bottom right, and open the flow step named `Upload GDrive "Cellmapper/" ++ N...`
6. Change the Google account to your Google Account
   * <a    href="https://user-images.githubusercontent.com/98231591/150895051-4e942d63-301f-4f2f-ae64-03fb32a8cf22.png">
       <img src="https://user-images.githubusercontent.com/98231591/150895051-4e942d63-301f-4f2f-ae64-03fb32a8cf22.png" height="30%" width="30%" />
     </a>
     <a    href="https://user-images.githubusercontent.com/98231591/150895456-37c94b8a-69a3-4bfb-964b-7d4ec73a92f2.png">
       <img src="https://user-images.githubusercontent.com/98231591/150895456-37c94b8a-69a3-4bfb-964b-7d4ec73a92f2.png" height="30%" width="30%" />
     </a>
     <a    href="https://user-images.githubusercontent.com/98231591/150896587-4f5e92e0-2748-4c9d-a2ba-f128f7cc6dcf.png">
       <img src="https://user-images.githubusercontent.com/98231591/150896587-4f5e92e0-2748-4c9d-a2ba-f128f7cc6dcf.png" height="30%" width="30%" />
     </a>
7. Unfortunately, the flow needs all the privileges it requests in order to exit Cellmapper, access the raw database, write to storage, and upload to Google Drive. Automate should request these permissions when you run the flow and will prompt to install various Automate plugins.
   * Perhaps in the future, Automate will support exporting flows as text files rather than opaque binary blobs. This feature has been [planning to add](https://groups.google.com/g/automate-user/c/Vk1XEUgYdQE/m/h3cjBfpsAQAJ) planned since 2017 with no apparent progress.

### Using the Automate flow ###
1. Just run the flow and let it work
   * If Cellmapper is running, the flow will command it to exit
   * If the flow exits Cellmapper, it will restart it after making a copy of the database.
2. A database containing the points you recorded is uploaded to Google Drive, where you can access it.

## ADB Backup Script ##
Unrooted and rooted phones

The [`Get-CellmapperDB.ps1`](https://github.com/eicednefrerdushdne/cellmapper-extensions/blob/main/Get-CellmapperDB.ps1) script uses `adb backup` to retrieve the protected raw database file without requiring root.

### Prequisites ###
Chocolatey is a quick and easy method to install the prerequisites. The command line to install each of the dependencies is included.

* [Android Debugging Bridge](https://developer.android.com/studio/command-line/adb)
  * `choco install adb`
  * Used to communicate with the phone and perform a backup
* [Tar](https://www.gnu.org/software/tar/) - included with Git, which you will likely use to download the repository
  * `choco install git`
  * Used to extract the backup
* [SQLite](https://www.sqlite.org/index.html)
  * `choco install SQLite`
  * Used to repair the database in case of the corruption that happens if the script is run while Cellmapper is recording.


### Operation ###
1. [Enable Developer Tools and USB Debugging](https://developer.android.com/studio/debug/dev-options#enable)
2. Connect your phone to your computer via USB
3. Run the [`Get-CellmapperDB.ps1`](https://github.com/eicednefrerdushdne/cellmapper-extensions/blob/main/Get-CellmapperDB.ps1) to perform the backup.
4. If your phone prompts to allow the computer to connect, tap `allow`.
5. Approve the backup when your phone prompts.
6. The backup is copied to your computer, where the script extracts and repairs the database file. 

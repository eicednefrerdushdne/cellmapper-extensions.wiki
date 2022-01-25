Before the data can be shown on the map, it must be copied from the phone and imported into a local database.

## Overview ##
There are two ways to retrieve the database from your phone

* Rooted phone, [LlamaLab Automate](https://llamalab.com/automate/), and Google Drive
* USB cable and ADB Backup

## Automate Flow ##
Rooted phones only.

An included Automate flow extracts the Cellmapper database and uploads it to Google Drive where it can be imported.

The flow only uploads the points which have been recorded since the last time the flow ran. This significantly reduces the time it takes to do the upload.

Setting up the Automate flow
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

